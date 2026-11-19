# Observability: instrumenting services, the platform, the Juice Agent

Three different jobs live under "observability". Work out which one you're doing:

1. **Making a service send good telemetry** — a Program.cs change in the service.
2. **Changing the Juice Observability platform** — the `Juice.Observability` repo (API, discovery, rules, Console).
3. **Juice Agent work** — custom actions, packaging and updating agents on hosts.

Platform docs to open for depth (in `Juice.Observability/docs/`): `telemetry-requirements.md` (what any service must
send), `signal-packs.md` (the Juice-specific contract), `deployment.md` and `runbook.md` (Juice Agents sections),
`architecture.md`. The framework side is documented at `juice-docs/content/core/observability/_index.md`.

## 1. Instrumenting a Juice service

```csharp
builder.Services.AddOpenTelemetry()
    .ConfigureResource(r => r.AddService("orders-api"))          // + namespace, environment, version, instance id
    .WithTracing(t => t.AddAspNetCoreInstrumentation().AddJuiceInstrumentation().AddOtlpExporter())
    .WithMetrics(m => m.AddAspNetCoreInstrumentation().AddJuiceInstrumentation()
                       /* .AddJuiceDeliveryMetrics()  only for dashboards on the old unprefixed meters */
                       .AddOtlpExporter())
    .WithLogging(l => l.AddJuiceInstrumentation().AddOtlpExporter()); // before the exporter: context + redaction
builder.Services.AddJuiceOpenTelemetry();   // mediator spans and metrics
app.UseMessageContext("orders-api");        // MessageContext + tags the server span
```

- `AddJuiceInstrumentation()` adds only the `"Juice"` ActivitySource and Meter. It does **not** collect
  `delivery.metrics`, `infra.rabbitmq.metrics`, `infra.nats.metrics`: that is `AddJuiceDeliveryMetrics()`.
- Prefer the prefixed names: `juice.delivery.attempts|successes|failures|duration` (10.14.0+) over
  `delivery_*_total`, which another library may also export. `juice.outbox.*` counts outbox deliveries only, not the
  local channel.
- Resource attributes the platform depends on: `service.name`, `service.namespace` (application), 
  `deployment.environment.name` (the older `deployment.environment` is not read), `service.instance.id`,
  `service.version`, `host.name`. Missing ones produce the symptoms in `telemetry-requirements.md` §7
  (service under `default`, environment `unspecified`, replicas merged).
- Send OTLP to the platform's Collector with its bearer token over TLS; telemetry that reaches ClickHouse any other
  way isn't seen.
- Testing spans without the SDK: `Juice.XUnit.ActivityCollector` (`collector.StartRoot()`, `WaitForAsync(traceId, name)`).

## 2. Changing the platform (`Juice.Observability`)

- .NET 10 SDK. `dotnet test` runs unit tests; integration tests need the local stack
  (`deploy/local/scripts/init.sh`, then `docker compose --profile test up -d --wait` in `deploy/local`) and skip otherwise.
  API: `deploy/local/scripts/run-api.sh` (:5180); Console: `cd console && npm ci && npm start` (:4200).
- **Juice-specific names live only in `src/Juice.Observability.Signals`** (`JuiceSignals`). A test fails if a Juice
  name is queried anywhere else. Adding, renaming or removing one bumps `JuiceSignals.Version` and the table in
  `docs/signal-packs.md`. Everything else should read OpenTelemetry semantic conventions only, so non-Juice services
  work too; a Juice-only feature must check `SignalPacks` (the pack can be switched off: `Signals:Juice:Enabled`) and
  stay silent — not alert *no data* — for services that don't send it.
- A framework rename needs a platform release that reads both names (fallback), never just the new one.
- **Migrations:** `dotnet tool restore && dotnet ef migrations add <Name> --project src/Juice.Observability.Data --output-dir Migrations`;
  `MigrationTests` fails if the model changed without one. Give new non-null columns a default.
- **Console** is Angular (`console/projects/juice-js/observability` is the published `@juice-js/observability`
  library; `console/src` is the reference app) and only talks to `/api/v1`. API DTO changes go in both the C# endpoint and
  `models.ts`/`api.service.ts`.
- New ClickHouse resource columns must be added to the allowlist that `ResourceColumnsTests` checks.
- e2e scripts in `console/e2e/*.mjs` drive the local stack through Keycloak (demo users alice=admin, erin=operator,
  victor=viewer).
- Versions: backend `<VersionPrefix>` in `Directory.Build.props` (tag `api-<v>`), console library `"version"` in
  `console/projects/juice-js/observability/package.json` (tag `console-<v>`) — released independently. PRs target
  `release/1.0`.

## 3. Juice Agent

The agent runs on a host, connects outbound over mTLS, and runs only typed, bounded, read-only (or explicitly
`Changing`) actions that both the platform-signed command and **the host's own allowlist** permit. There is no action
that runs a script or command, by design — don't add one.

**Custom action** (in the customer's own agent build; full example `samples/Juice.Observability.Agent.Sample`):

```csharp
public sealed record QueueDepthParameters(
    [property: MaxLength(64), RegularExpression("^[a-z0-9-]+$")] string Queue);

public sealed class QueueDepth : AgentAction<QueueDepthParameters>
{
    public override string Name => "acme.queue_depth";   // own prefix; built-in names are taken
    public override string Description => "Messages waiting in a queue.";
    // override Changing => true if it alters the host (admins only, approval policy applies); Timeout ≤ 5 min
    protected override Task<object?> RunAsync(QueueDepthParameters p, CancellationToken ct) => ...;
}
// Program.cs
return await JuiceAgent.RunAsync(args, a => a.Add<QueueDepth>());
```

Parameters: `string`/`int`/`long`/`bool` only; strings need `[MaxLength]`; bound with `[Range]`,
`[RegularExpression]`, `[AllowedValues]`. Invalid schema or a duplicate/built-in name exits the agent with code 78.
Then list it in each host's `Allowlist:Actions` (`"Values": { "param": [...] }` narrows values — see
`deploy/local/agent.json`). The agent reports its actions at startup; the platform refuses a custom action (400) until
it has been reported.

**Releasing and updating an agent:**

1. Once: `dotnet run deploy/agent/pack.cs -- --new-key release.key` (keep the private key offline).
2. `dotnet publish <agent project> -c Release -o out -p:Version=<v>` then
   `dotnet run deploy/agent/pack.cs -- --publish out --key release.key --out <PACKAGES>`; copy the zip + `.sig` into
   `Agents:PackageDirectory` and check `GET …/agents/packages`.
3. Admin issues `agent.update` with `{ "version": "<v>" }` (Console agent page or `POST …/agents/{id}/commands`).
   `Delivered` during a ~2-minute trial, then `Succeeded`, or `Failed` with `rolled_back: …` (the old version runs again).
4. Hosts can update only under `juice-agent-launcher` with a restart policy, with `agent.update` allowlisted and the
   release key in `Agent:ReleaseKeyFiles` (otherwise `updates_unavailable` / `no_release_key`). A plain
   `Dockerfile.agent` container is updated by its image instead.

Local end-to-end checks: `node console/e2e/agent.mjs` (enroll), `agent-custom.mjs` (sample action), `agent-update.mjs`
(update + rollback).
