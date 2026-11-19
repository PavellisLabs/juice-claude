# Building on the Juice framework

The detailed notes are in `framework/` next to this file. This page tells you which one to open, and lists the
mistakes that come up most. They describe the code at the time they were written: when a detail matters, confirm it
in the framework source (`Juice/core/src/` in a checkout of creatorflow-io/Juice), and fix the note if it's wrong.

| You're touching | Open |
|---|---|
| Which project does what, layering, dependencies, target frameworks | [framework/architecture.md](framework/architecture.md) |
| Entities, aggregates, `OperationResult`, DbContextBase, UnitOfWork, `IsManaged` writes, multi-tenant EF, audit attributes | [framework/domain-patterns.md](framework/domain-patterns.md) |
| Registering things: builders, lifetimes, keyed services, OutboxProxy, behavior order | [framework/di-patterns.md](framework/di-patterns.md) |
| Publishing: route selection, `IMessageService` vs `IOutboxService`, local / local-channel, policy config, testing | [framework/messaging-usage.md](framework/messaging-usage.md) (start here for messaging) |
| Outbox internals: delivery hosted services, intents, states, retries | [framework/messaging-outbox.md](framework/messaging-outbox.md) |
| MultiTenant, Options (`IOptionsMutable`), tenant configuration, Redis, logging providers, AspNetCore modular startup | [framework/extensions.md](framework/extensions.md) |

The core repo targets `netstandard2.1` for libraries and `net6.0;net8.0;net9.0` (newer repos add `net10.0`). Check
`Directory.Build.props` for the current list before adding a TFM-specific API.

## The request path, end to end

```
HTTP / gRPC / consumer / hosted job
  └─ MessageContext initialized (correlation, causation, execution, source, tenant)
      └─ IMediator.Send(command)                      Juice.MediatR
          ├─ IdempotencyRequestBehavior  (IIdempotentRequest: dedupe)
          ├─ TransactionBehavior         begin tx → handler → SaveChanges → domain events
          │                              → audit/data-change events → outbox save → commit
          └─ OperationExceptionBehavior  exception → IOperationResult
              └─ handler: mutate aggregate, raise events, return IOperationResult
  outbox row(s) ──► DeliveryHostedService<TContext> (per publisher × intent:
                    send-pending, retry-failed, recover-timeout)
                    └─ ITransportPublisher (keyed: rabbitmq, nats, local, local-channel)
  consumer ──► headers → MessageContext → tenant (x-tenant-id) → idempotency
               ("{EventName}:{Source}:{MessageId}") → handlers in a new scope → ack / retry / park
```

Reading this path is the fastest way to know where a change belongs: routing rules belong in the publishing policy
config, not in handlers; dedupe belongs in idempotency, not ad-hoc lookups; tenancy is resolved before your handler runs.

## Mistakes that come up most

- **Calling `SaveEventsAsync` or a transport publisher yourself.** `TransactionBehavior` saves the outbox inside the
  transaction; add events with `IOutboxService.AddEventAsync` / domain events / `IMessageService` and let it commit.
- **MessageContext not initialized** → NullReference/InvalidOperation deep in messaging. In background loops call
  `MessageContext.Initialize(...)` at the start of each iteration, not once at startup.
- **Local-channel handlers not found:** register with `consumer.Subscribe<TEvent, THandler>()`; resolution is by
  `IIntegrationEventHandler<T>`, not the concrete type.
- **Double processing on the `local` route** when no `IIdempotencyService` is registered.
- **Two startups each registering delivery** produce duplicate `DeliveryHostedService`s for one publisher × intent;
  keep one registration point (the host).
- **Delivery policy keys** are `"PublisherKey:IntentName:ContextTypeName"` with the short type name; anything else
  silently falls back to `"default"`.
- **A custom `IOutboxRepository`** must call `EnsureAssociatedConnection()` to share the business transaction.
- **Keyed services clash:** two RabbitMQ consumers can't share a key (since 10.13 `AddConsumer` throws); readiness per
  consumer is `RabbitMQConsumerStatus` / `AddRabbitMQConsumerHealthCheck(key, ...)`.

## Changing the framework itself

- Public API is consumed by many repos: prefer additive changes; when behavior changes, say so in the CHANGELOG under
  the package it affects.
- Keep instrumentation in the core packages on the plain .NET APIs (`ActivitySource "Juice"`, `Meter "Juice"`); only
  `Juice.OpenTelemetry` references the OpenTelemetry SDK. Telemetry must never fail a business operation.
- The integration test that exercises the whole stack is `Juice.Integrations.Tests/TransactionBehaviorTest.cs`.
- Build: `dotnet build Juice.sln`; test a project with `dotnet test core/test/<Project> -f net9.0` (pick an installed TFM).
