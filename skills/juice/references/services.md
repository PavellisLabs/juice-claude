# Juice services

Each service is its own repo under `services/<name>/`, consuming the framework as NuGet packages. Before working in
one, read its `CLAUDE.md` (build, test and migration commands differ per repo) and, if present, `specs/` and
`.specify/memory/constitution.md` — the speckit flow (`/speckit.specify`, `.plan`, `.tasks`, `.implement`) is how features
are planned there, and a feature's spec beats general advice.

| Folder | Repo | What it does |
|---|---|---|
| `audit` | Juice.Audit | Access logs and data audits; outbox for data changes, batch exporter, collector with idempotent writes; `@juice-js/audit` console pages |
| `workflow` | Juice.Workflow | BPMN-style engine: definitions as fluent code, BPMN XML, YAML or DB; gRPC Start/Resume/Catch; two DbContexts (definitions+outbox, persisted state) |
| `storage` | Juice.Storage | Resumable chunked uploads, local/remote stores; pairs with `juice-upload` on the client |
| `multitenant` | Juice.MultiTenant | Tenant lifecycle and per-tenant settings over Finbuckle; REST and gRPC |
| `bgservice` | Juice.BackgroundService | Background job scheduling and execution (still on the 9.0 line) |
| `distributed-lock` | Juice.Locks | Distributed locks (Redis, ...) |
| `timer` | Juice.Timer | Scheduled tasks |
| `logging` | Juice.Logging | Structured logging providers |
| `measurement` | Juice.Measurement | `ITimeTracker` timing |
| `plugins` | Juice.Plugins | Plugin loading and management |
| `notifications` | Juice.Notifications | Notifications with providers (email, SMS, push, chat, Telegram) |
| `media-processing`, `archive` | local only | experimental / older |

## Layout of a service

```
src/
  Juice.<Svc>.Abstractions/      interfaces only (optional; small services fold this into the core)
  Juice.<Svc>/                   domain + application logic; Builder/ and DependencyInjection/
  Juice.<Svc>.EF/                DbContext, configurations, repositories
  Juice.<Svc>.EF.PostgreSQL/     migrations for PostgreSQL
  Juice.<Svc>.EF.SqlServer/      migrations for SQL Server
  Juice.<Svc>.Api.Contracts/     DTOs, protos
  Juice.<Svc>.Api/               endpoints/controllers, gRPC services, command handlers
  Juice.<Svc>.Messaging/         integration events and consumers (when the service talks over the bus)
  Juice.<Svc>.App/               host (Program.cs), when the service runs standalone
test/
  Juice.<Svc>.Tests/             unit + IgnoreOnCIFact integration tests
  Juice.<Svc>.Tests.Host/        ASP.NET Core host for end-to-end scenarios (where needed)
```

`services/audit` is the recent, complete example (both migration projects, Messaging, AspNetCore); copy its shape
rather than inventing one. `services/notifications` shows the providers pattern (`Providers.*`) but has only a PostgreSQL
migration project so far — don't take that as the norm.
`tools/Juice.Template` is an older scaffold — check it against a current service before relying on it.

## Adding a new service — checklist

1. Create the repo layout above with `Directory.Build.props` copied from a current service (TFMs, `JuiceVersion`, test SDK).
2. Core registration returns a builder: `services.AddNotifications(config) → NotificationsBuilder`, add-ons chain from it.
   Introduce a builder as soon as there would be two overloads differing by an optional component.
3. Commands/queries via `Juice.MediatR` returning `IOperationResult`; data-changing commands run under `TransactionBehavior`.
4. If the service emits events: domain events + outbox (`IOutboxContext` on the DbContext, or the shared outbox context);
   `[Domain("X")]` on integration events; publishing policy in config, not code.
5. If it consumes: subscribe through the EventBus builder, make consumer-side commands `IIdempotentRequest`, register an
   `IIdempotencyService`, resolve tenants with `IScopedTenantResolver`.
6. Initialize `MessageContext` in the host (`app.UseMessageContext("<service>")`) and in every hosted service loop.
7. Multi-tenant entities: `IsMultiTenant(SharingType)` in their configuration.
8. **Both** migration projects, generated from the same model change in the same commit.
9. Instrument it for the platform (see `observability.md`): `AddJuiceInstrumentation()` on traces, metrics and logs.
10. Tests: domain/handler unit tests that run on CI; infrastructure tests as `IgnoreOnCIFact`.

## Changing an existing service

- **Migrations:** run `dotnet ef migrations add <Name>` once per provider project with the startup project the repo's
  `CLAUDE.md` names (often a test host). Check the generated SQL: a new non-null column on an existing table needs a
  default (`defaultValue` / `defaultValueSql`), or upgrades fail on populated tables.
- **Framework version:** services pin `<JuiceVersion>10.10.*$(JuiceRefSuffix)</JuiceVersion>`; outside CI the suffix is
  `-alpha.*`, so a local build picks up framework alphas. Raise the pin only when the service needs a newer framework
  API, and say which framework version it now requires; some repos pin individual packages separately
  (e.g. `JuiceMessagingVersion`) with a comment explaining why — keep that pattern.
- **Naming:** `_camelCase` private fields, `I` interfaces, `Async` suffix on async methods (except framework overrides
  such as `IRequestHandler.Handle`), `T` type parameters, `Attribute`/`Exception` suffixes.
