---
type: llm
focus: trace
weight: 1
---

The result matches this description: A Program.cs/config change that adds AddJuiceInstrumentation to traces, metrics and logs plus UseMessageContext, sets service.name, service.namespace, deployment.environment.name and service.instance.id, sends OTLP to the platform Collector with its token, and sets up a DeliveryFailureRate rule that reads juice.delivery.* rather than relying on the unprefixed delivery_* meters.
