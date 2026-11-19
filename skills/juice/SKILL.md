---
name: juice
description: How to work on the Juice .NET framework (creatorflow-io) and everything built on it — the core packages (Juice.MediatR, Juice.EF, Juice.Messaging outbox, EventBus RabbitMQ/NATS, MultiTenant, OpenTelemetry), the Juice.* microservices (Audit, Workflow, Storage, BgService, MultiTenant, Locks, Timer, Logging, Measurement, Plugins, Notifications...), the Juice Observability platform and its Juice Agent, and the juice-docs site. Use it whenever code references Juice.* namespaces or packages, IMediator/IOperationResult/TransactionBehavior/MessageContext/outbox/IMessageService, when adding or changing a command, handler, domain or integration event, consumer, DbContext or migration in a Juice repo, scaffolding a new Juice service, instrumenting a service for the observability platform (signal packs, rules, SLOs) or writing a Juice Agent custom action, and for Juice version bumps, CHANGELOG entries, alpha/release branches, PRs and juice-docs updates — even if the user doesn't say "Juice".
---

# Juice

Juice is a framework for auditable, multi-tenant, event-driven .NET microservices: DDD aggregates, CQRS through its own
mediator, a transactional outbox, RabbitMQ or NATS JetStream, Finbuckle multi-tenancy, EF Core on PostgreSQL **and** SQL
Server. Services, the observability platform and the docs are separate repos that consume it as NuGet packages.

Most mistakes in this codebase come from treating it like a generic ASP.NET Core app: reaching for the MediatR NuGet
package, throwing from handlers, publishing to a broker directly instead of through the outbox, or adding a migration for
one database only. The rules below exist to prevent exactly those.

## Find your bearings first

| Repo (local folder) | GitHub | Default work branch |
|---|---|---|
| `Juice/` — core framework, `Juice.sln` | creatorflow-io/Juice | `release/10` (alphas publish from `release/*`) |
| `services/<name>/` — one repo per service | creatorflow-io/Juice.Audit, .Workflow, .Storage, .MultiTenant, .Locks, .Timer, .Logging, .Measurement, .Plugins, .BackgroundService, .Notifications | usually `release/10` (bgservice still `release/9.0`) |
| `Juice.Observability/` — platform, Console, Juice Agent | creatorflow-io/Juice.Observability | PRs into `release/1.0` (`main` lags) |
| `juice-docs/` — Hugo site | creatorflow-io/juice-docs | PRs into `master`, which deploys |
| `juice-layout/`, `juice-tenants/` — Angular `@juice-js/*` | creatorflow-io/... | `alpha` first, then merge to `master` |

Check `git branch --show-current` and the repo's own `CLAUDE.md` before changing anything; services carry speckit
specs in `specs/` and a constitution in `.specify/memory/` that override general guidance here.

## Rules that hold everywhere

1. **Mediator is `Juice.MediatR`,** not the MediatR NuGet package (that one is only used for registration helpers).
   Handlers return `ValueTask`; pipeline behaviors have an `int Order`, ascending = outermost first
   (`IdempotencyRequestBehavior` `int.MinValue` → `TransactionBehavior` `int.MaxValue - 20` → `OperationExceptionBehavior` `int.MaxValue - 10`).
2. **Handlers return `IOperationResult` / `IOperationResult<T>`** (`OperationResult.Success`, `.Result(...)`, `.Failed(...)`,
   `.NotFound()`...) rather than throwing — callers, the API layer and telemetry (`juice.dispatch.result`) all read the result.
3. **Commands that change data go through `TransactionBehavior`:** SaveChanges → domain events → audit/data-change events →
   outbox save → commit, all in one DB transaction. Never call a transport publisher from a handler; raise a domain event or use
   `IMessageService`/the outbox so the message is stored atomically with the data.
4. **`MessageContext` (AsyncLocal) must be initialized at every entry point:** `app.UseMessageContext("<service>")` for HTTP,
   automatic in consumers, explicitly in hosted services/jobs, `[InitializeMessageContext]` in tests.
5. **Every persisted model ships migrations for both PostgreSQL and SQL Server** (`*.EF.PostgreSQL` and `*.EF.SqlServer`
   projects). A migration for one provider only is a bug.
6. **Multi-tenancy:** entity configs declare `IsMultiTenant(SharingType)`; outside HTTP use `IScopedTenantResolver`; the root
   tenant owns only Global entities.
7. **Integration events** carry `[Domain("X")]` for publishing-policy routing; consumer-side commands implement
   `IIdempotentRequest`.
8. **DI follows the builder pattern:** `services.AddX(config)` returns an `XBuilder` that optional add-ons chain from
   (`AddMessaging(b => ...)`, `AddDelivery(...)`, `AddEventBus().AddRabbitMQ(...)`).
9. **Tests:** infrastructure-dependent tests use `IgnoreOnCIFact` (they need SQL Server/LocalDB, PostgreSQL, RabbitMQ, NATS,
   Redis or a local stack); say which ones you couldn't run rather than calling the suite green.

## Pick the reference for the task

Read only what the task needs:

| Task | Read |
|---|---|
| Write or change code using the framework: commands, behaviors, entities, outbox, consumers, DI, multi-tenancy | [references/framework.md](references/framework.md) — it routes to the deep architecture notes |
| Create a new service, or add a feature/entity/migration to an existing one | [references/services.md](references/services.md) |
| Instrument a service, signal packs, platform rules/SLOs, Juice Agent actions and updates | [references/observability.md](references/observability.md) |
| Bump a version, write a CHANGELOG entry, push, open a PR, update or rebuild juice-docs | [references/release-and-docs.md](references/release-and-docs.md) |

A change that spans layers (e.g. a new framework metric the platform reads, then documented) touches several: do them in
dependency order — framework, then consumers (services/platform), then docs — and keep each repo's release rules.

## Release discipline (short form)

Test on alphas; release stable versions in batches when a set of work is done; don't propose a version bump per fix (only a
security or data-loss fix ships alone); hold dependent releases until they can move to the framework version they need; never
touch a published version. Details and mechanics in [references/release-and-docs.md](references/release-and-docs.md).
