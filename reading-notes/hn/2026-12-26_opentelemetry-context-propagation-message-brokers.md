1. Title
When OpenTelemetry context survives a message broker, and when it doesn't

2. Source
Author / Organization: Joe Horsnell (Signadot / CNCF Blog)
Link: https://www.cncf.io/blog/2026/12/25/when-opentelemetry-context-survives-a-message-broker-and-when-it-doesnt/
Date: December 25, 2026

3. One-line Summary
Testing nine OpenTelemetry setups across eight languages against real Kafka (`3.9.1`) and RabbitMQ (`3.13`) brokers reveals that publishing context works nearly everywhere, while consuming silently starts a new trace or drops W3C `baggage` in five of nine setups—with only Java and Node.js passing zero-code end to end.

4. Key Points
- **Three requirements across an async hop**: (1) the producer writes context into Kafka record or AMQP message headers, (2) the consumer reads those headers back out, and (3) the extracted context is made *current* when the handler runs—step 3 is where most failures happen.
- **Test harness and failure taxonomy**: Signadot built `github.com/signadot/context-propagation-matrix` (`run-2026-12-14.2`, results published at `contextpropagation.io`) using naive relay apps with `OTEL_PROPAGATORS=tracecontext,baggage` against Kafka `3.9.1` and RabbitMQ `3.13`, recording three outcomes: `Pass`, `Fail` (nothing arrived), and `New trace` (most misleading because UIs still show spans while silently losing the original trace ID and `tracestate`).
- **Publish works; consume breaks**: Eight of nine setups injected trace context and baggage on publish (only PHP failed to inject by default). On consume, five of nine lost trace continuity, baggage, or both on at least one broker.
- **Zero-code winners vs. manual wiring**: Only Java (`agent 2.34.0`) and Node.js (`auto-instrumentations 0.84.1`) passed Kafka and RabbitMQ publish+consume zero-code. Go (`SDK 1.48.0`) and Rust (`SDK 0.33.1`) passed only when hand-wired.
- **Two root causes**: (1) OpenTelemetry messaging semantic conventions recommend *span links* rather than parent-child links by default (sensible for multi-producer batches, but links do not activate context or carry `baggage`), and (2) client API shape—callback APIs can wrap handler execution directly, whereas pull/`poll()` loops return before user code runs.
- **Notable per-language pitfalls**:
  - Python (`distro 0.67b1`): `pika` (RabbitMQ) passes by wrapping callbacks; `confluent-kafka 2.16.2` wraps `poll()` and attaches only its own consumer span (`python-contrib #1674`), dropping trace and baggage.
  - .NET (`auto-instrumentation 1.20.0`): `Confluent.Kafka 2.16.0` intentionally uses span links since `1.7.0` (`dotnet-instrumentation #3434`); `RabbitMQ.Client 7.3.0` propagates trace ID and `tracestate` natively but drops `baggage` (`dotnet-instrumentation #3662`).
  - Ruby (`SDK 1.14.0`): `rdkafka` passes, but `bunny 3.6.0` keeps the producer only as a link (`ruby-contrib #526`), and Ruby's gRPC server is uninstrumented.
  - PHP (`SDK 1.15.0`): Kafka publish injects headers only when calling `producev()` with the optional `$headers` array (even empty); `php-amqplib` has no instrumentation at all.
  - Go (`otelc 1.3.0`, compile-time): publish works via `context.Context`, but consume loops run with a background context (`go-compile-contrib #74`).
- **Silent version-drift hazard**: Node.js apps using `amqplib 2.x` received zero RabbitMQ propagation (and zero warnings) until `auto-instrumentations-node 0.78.0` widened version support in July 2026 (`js-contrib PR #3573`).

5. Deep Dive (Structured Understanding)
Problem
Distributed tracing and baggage-driven routing (e.g., Signadot request routing or multi-tenant propagation) work seamlessly over synchronous HTTP/gRPC in OpenTelemetry, but silently break across asynchronous message brokers like Kafka and RabbitMQ. Because consumers still emit spans with no logged errors, tracing UIs mask broken trace IDs, dropped `tracestate`, and missing W3C `baggage`.

Approach
1. **Test black-box header survival**: Build minimal relay apps that forward known `traceparent`, `tracestate`, and `baggage` headers through real Kafka `3.9.1` and RabbitMQ `3.13` containers without touching headers manually, then inspect raw outbound headers at an uninstrumented sink.
2. **Isolate library-level behavior**: Separate publish failures from consume failures and distinguish callback-based APIs (`pika`, `bunny`) from pull-based loops (`confluent-kafka`, Go `otelc`), tracing each gap to OpenTelemetry semantic conventions or open upstream issues.
3. **Verify and patch explicitly**: Test real services by publishing a message with known `traceparent`/`baggage` headers to a live consumer and logging outbound headers. Where instrumentation only links or drops baggage, extract headers with the language's propagator API and activate context (e.g., `context.attach(propagate.extract(carrier))` in Python or `OpenTelemetry::Context.with_current` in Ruby) inside the handler—while keeping span links for true multi-producer batches.

Key Insight
Whether OpenTelemetry context survives a message broker depends far more on the *specific client library, API shape, and instrumentation version* than on the programming language or OpenTelemetry itself—and because a tracing backend only displays context that survived, verifying propagation requires inspecting raw outbound headers rather than trusting trace visualizations.

Result / Impact
Teams gain an empirical compatibility matrix (`run-2026-12-14.2`) and a reproducible open-source test harness (`signadot/context-propagation-matrix`) to validate library upgrades before rollout, pinpointing exact upstream workarounds for Python, .NET, Ruby, PHP, and Go.

6. Why It Matters
- **Reliability / Observability**: Exposes a silent observability failure mode—broken trace linkage and dropped `tracestate`/`baggage`—that leaves dashboards looking healthy while destroying end-to-end root-cause analysis across Kafka and RabbitMQ.
- **Backend & Distributed Systems**: Crucial for any system using W3C `baggage` for non-tracing behavior (canary routing, tenant isolation, sandbox routing, feature flags), where losing baggage silently misroutes traffic.
- **Platform Engineering**: Gives platform teams a concrete pre-upgrade regression check for auto-instrumentation agents and broker client libraries instead of assuming "zero-code OpenTelemetry" behaves identically across polyglot microservices.

7. Critical Analysis
- **Direct-handler test assumption**: Every relay app sends its outbound call synchronously inside the handler callback or consume loop. Real services that hand work off to thread pools, async task queues, or batch workers can still drop context even in Java and Node.js setups marked `Pass`.
- **Two brokers and point-in-time versions**: The matrix covers only Kafka (`3.9.1`) and RabbitMQ (`3.13`) on specific December 2026 SDK/client versions—leaving SQS, Pub/Sub, NATS, Pulsar, and other client libraries untested without running the harness yourself.
- **PHP protocol asymmetry**: PHP's Kafka/RabbitMQ results are constrained by test-app coverage (no gRPC server in the PHP app; HTTP is the only instrumented outbound client), so non-HTTP hops drop context completely even when HTTP shows `New trace`.
- **Semantic convention trade-off is justified for batches**: The post rightly notes that span links remain better for true batch consumers; forcing a single parent context there would misattribute latency and baggage to one arbitrary producer.

8. Connections
- **W3C Trace Context / Baggage Spec Boundaries**: Because W3C Trace Context and Baggage were specified around synchronous HTTP headers, adapting them to asynchronous queues forces each instrumentation library to make ad-hoc decisions about context activation, batching, and link-vs-parent semantics.
- **Silent Failure Modes in Observability Pipelines**: Mirrors the same class of silent blind spots seen in dropped `traceparent` headers behind proxies or unmonitored SLO rules—if you don't assert *positive receipt* of raw telemetry headers end to end, absence looks identical to normal operation.
- **Zero-Code Instrumentation Trade-Offs**: Highlights the hidden operational cost of agent/compile-time auto-instrumentation (Go `otelc`, Python `distro`, Node.js `auto-instrumentations`)—minor library version bumps can silently disable instrumentation with zero warnings.

9. Keywords
OpenTelemetry, Distributed Tracing, Context Propagation, W3C Trace Context, W3C Baggage, Kafka, RabbitMQ, Message Brokers, Auto-Instrumentation, Observability

10. TL;DR
Signadot tested nine OpenTelemetry setups across eight languages against Kafka (`3.9.1`) and RabbitMQ (`3.13`) using `signadot/context-propagation-matrix`: publishing worked in eight of nine setups (all except PHP), but consuming silently started a new trace or dropped `baggage` in five of nine—only Java and Node.js passed zero-code end to end.
Failures stem from semantic conventions favoring span links over active parent context and from pull/`poll()` consumer APIs (plus specific gaps like .NET `RabbitMQ.Client` dropping baggage, PHP `producev()` needing `$headers`, and Go `otelc` lacking consume-loop capture).
Because tracing UIs mask broken traces and silent version drift, teams relying on trace continuity or W3C `baggage` should test raw outbound headers directly and manually attach extracted context per message where needed (keeping links for multi-producer batches).
