1. Title
Running shared MCP memory for coding agents on Kubernetes: Stateless replicas, lease coordination, and guardrails

2. Source
Author / Organization: Mohammad Lareb Zafar (ClickHouse / CNCF Blog)
Link: https://www.cncf.io/blog/2026/12/29/running-shared-mcp-memory-for-coding-agents-on-kubernetes-stateless-replicas-lease-coordination-and-guardrails/
Date: December 29, 2026

3. One-line Summary
Drawing from operating ClickHouse Loom on Kubernetes, this post shows how standard primitives—stateless Streamable HTTP replicas, replica-aware rate limits, storage-backed leases, config-drift heartbeats, isolated `StatefulSet` indexers, IMDS-blocking `NetworkPolicy`, and request-ID-correlated telemetry—turn a laptop MCP server into a resilient multi-tenant platform service.

4. Key Points
- **Stateless MCP edge (`POST /mcp`)**: MCP's Streamable HTTP transport carries a single JSON-RPC message or batch (`1`–`64` requests) with plain JSON responses. Keeping session state out of pod memory lets any replica behind a standard `Deployment`, `Service`, and `Ingress` verify bearer tokens and serve requests with no sticky sessions.
- **Day-two rollout, drain, and HPA settings**: Rollouts use `maxUnavailable: 0`, `maxSurge: 1`, and a readiness probe on `/v1/health/ready` (`5 s` period, threshold `2`). `PodDisruptionBudget` (`maxUnavailable: 1`) sets `unhealthyPodEvictionPolicy: AlwaysAllow` so a single wedged unready pod cannot block node drains. CPU `HorizontalPodAutoscaler` (`autoscaling/v2`) uses `stabilizationWindowSeconds: 600` and scales down at most one pod per `120 s` to avoid wasting warm git-mirror clones.
- **Replica-aware local rate limiting**: Static per-pod caps silently multiply allowed traffic as HPA scales out, while central limiters add per-call latency. Instead, each replica heartbeats to a shared `instances` table every `10 s` and divides the deployment-wide refill rate by live replica count—while keeping the *full* configured burst capacity per replica, because uneven load balancing causes split bursts to reject roughly a quarter of legal requests near the limit. Genuine limit breaches return HTTP `429`, `RATE_LIMITED`, and `retry_after_s`.
- **Storage-backed leases over init-container races**: Schema migrations use a `migrate` lease (first pod runs migrations while peers wait behind a `15-minute` `startupProbe`: `periodSeconds: 10`, `failureThreshold: 90`). Retention sweeps, cleanup, and index scheduling run under a `workers_supervisor` lease.
- **Detecting silent configuration drift**: Each replica heartbeats a fingerprint of must-match settings (embedding provider, model, dimensions) plus an HMAC fingerprint of its root signing secret. A drifted pod fails readiness, returns `503 CONFIG_DRIFT`, and closes the connection so retries route to healthy pods—paired with Helm template checks to block accidental un-published changes.
- **Isolating compiler-backed indexing**: Heavy code indexing moves off web pods into an optional `StatefulSet` (`<release>-workers`) with a headless `Service`, `podManagementPolicy: Parallel`, per-pod `volumeClaimTemplates` PVCs (retaining git mirrors across rollouts), `persistentVolumeClaimRetentionPolicy: Delete` for `whenScaled`/`whenDeleted`, `topologySpreadConstraints` (`ScheduleAnyway`), and a `PodDisruptionBudget` (`maxUnavailable: 1`).
- **Default-on metadata guard + scoped tools**: Even before enabling full `NetworkPolicy` lockdown, a default policy blocks cloud IMDS CIDRs (`169.254.169.254/32`, `fd00:ec2::254/128`, `fd20:ce::254/128`) against SSRF credential theft. Full mode restricts egress to `kube-dns` / NodeLocal DNSCache (`169.254.20.10/32`), internal/storage ports, `443`, and EKS Pod Identity (`169.254.170.23/32`). Secrets use `existingSecret` scoped per role, and MCP connections restrict tools via query rosters (`?toolset=core`, `coding`, `readonly`, `coding+tracker`) or exported JSON/Cedar manifests.
- **Three-layer correlated observability**: One request ID links an operation ledger (caller, tool, duration, tokens), OpenTelemetry (OTLP traces/logs/metrics), and SQL/storage query comments—paired with `PrometheusRule` alerts gated on `startupProbe` duration and unit-tested with `promtool` in CI.

5. Deep Dive (Structured Understanding)
Problem
AI coding agents quickly outgrow single-container laptop MCP plugins once developers and CI pipelines need shared session handoffs, architectural memory, and live code indexing across repositories. Naive Kubernetes deployments hit classic platform traps: sticky-session sprawl, wedged node drains, HPA thrashing, multiplied rate limits, init-container migration races, silent embedding/secret drift, noisy-neighbor compiler jobs, IMDS SSRF exposure, and unattributable 3 a.m. database spikes.

Approach
1. **Treat the MCP edge as a stateless HTTP tier**: Push session state out of pods using Streamable HTTP (`POST /mcp`), tune rollout/PDB/HPA knobs for warm-cache stability, and pair local token buckets with a `10 s` shared-table replica count heartbeat.
2. **Coordinate singletons and guard invariants explicitly**: Replace init-container migration races with storage-backed leases (`migrate`, `workers_supervisor`), detect embedding/secret mismatches via heartbeat fingerprints (`503 CONFIG_DRIFT`), and isolate compiler-tier indexing in a PVC-backed `StatefulSet` with `Delete` retention.
3. **Constrain blast radius and unify telemetry**: Ship an IMDS-blocking `NetworkPolicy` on by default, scope secrets and MCP tool rosters per connection, and thread one request ID through operation logs, OTel spans, and database query comments with CI-tested `PrometheusRule` alerts.

Key Insight
Shared AI agent memory does not require a bespoke orchestration layer—standard Kubernetes primitives work cleanly once you explicitly handle the stateful edges: *don't split burst budgets evenly across uneven load balancers*, *treat embedding-model mismatch as a readiness-failing drift bug*, and *correlate MCP tool calls all the way into storage query comments*.

Result / Impact
Teams get a concrete, production-grounded five-point readiness checklist and reusable Kubernetes configuration blueprint for operating shared MCP memory and code-intelligence services (as implemented in ClickHouse Loom) without sticky routing, wedged drains, or blind-spot incidents.

6. Why It Matters
- **Kubernetes & Platform Engineering**: Catalogs real day-two defaults engineers routinely miss (`unhealthyPodEvictionPolicy: AlwaysAllow`, `persistentVolumeClaimRetentionPolicy: Delete`, `ScheduleAnyway` with zonal PVCs, `promtool` CI tests for `PrometheusRule`).
- **AI Engineering / Secure AI**: Addresses operational and security realities specific to shared agent infrastructure—silent vector-index corruption from mismatched embedding models, per-connection MCP toolset scoping (`?toolset=readonly`), and default-on IMDS egress denial against SSRF.
- **Reliability / Observability**: Shows how injecting request IDs into database query comments closes the gap between opaque LLM/MCP tool latency and concrete storage-layer root cause.

7. Critical Analysis
- **Missing quantitative production benchmarks**: Although the post states that dividing burst capacity across 50 replicas falsely rejects "roughly a quarter of legal requests," it does not share traffic profiles, ClickHouse/DB sizing, lease TTL/failover timings, or end-to-end latency overhead from the `10 s` heartbeat table and query comments.
- **Single-secret / shared-backend trust model**: The stateless edge assumes every web replica verifies bearer tokens against a shared root signing secret (distributed via `existingSecret`), which works inside a trusted single-org cluster but requires stronger tenant isolation if exposed externally across untrusted orgs.
- **Rate-limiter burst trade-off**: Keeping the *full* burst capacity on every replica avoids false 429s under skewed load balancing, but conversely allows a coordinated caller spread across all replicas to burst up to `N * burst` briefly until refill kicks in.
- **First-party authorship**: Written by the creator of ClickHouse Loom; while commendably free of product pitches and rich in generic Kubernetes patterns, the article presents settled design choices without contrasting alternatives (e.g., Redis/Envoy global rate limiting, Kubernetes `Lease` objects vs. DB-backed leases, or `kube-scheduler` pod-priority preemption).

8. Connections
- **Kyverno Assistant & Agent Security Boundaries (Dec 2026)**: Complements Kyverno's OpenShell sandbox approach—where Kyverno isolates *local agent execution* via proxy egress rules, this pattern hardens the *shared cluster-side MCP service* via IMDS-blocking `NetworkPolicy`, scoped secrets, and `?toolset=` rosters.
- **Kubernetes Pod/Node Operations (`unhealthyPodEvictionPolicy` & Zonal PVCs)**: Builds directly on Kubernetes lifecycle nuances—a standard `PodDisruptionBudget` blocks cluster upgrades/drains if a pod is permanently unready unless `AlwaysAllow` is set, and `ScheduleAnyway` avoids deadlocks when a bound zonal PVC pins a worker pod.
- **SQL Comment Attribution (`sqlcommenter` / OTel Context Propagation)**: Extends the same end-to-end trace-correlation philosophy as `sqlcommenter` and OpenTelemetry context propagation—bridging the gap between high-level RPC/agent calls and low-level database execution plans.

9. Keywords
Kubernetes, MCP (Model Context Protocol), AI Coding Agents, Stateless Replicas, Lease Coordination, PodDisruptionBudget, NetworkPolicy, Rate Limiting, Configuration Drift, OpenTelemetry

10. TL;DR
Running shared MCP memory for coding agents on Kubernetes works best with standard primitives: stateless Streamable HTTP replicas (`POST /mcp`), `PodDisruptionBudget` with `unhealthyPodEvictionPolicy: AlwaysAllow`, slow-scale-down HPA (`600 s` window), and `10 s` heartbeat-driven replica-aware rate limits (dividing refill rate while keeping full per-replica burst).
Reliability hinges on catching subtle failure modes: storage-backed leases (`migrate`, `workers_supervisor`) instead of init-container races, heartbeat fingerprint checks returning `503 CONFIG_DRIFT` on mismatched embedding models/secrets, and isolating compiler-tier indexers in a PVC-backed `StatefulSet` with `Delete` retention.
Security and observability close the loop via default-on IMDS-blocking `NetworkPolicy`, scoped secrets and `?toolset=` rosters, and request IDs propagated across operation logs, OpenTelemetry traces, and DB query comments with `promtool`-tested `PrometheusRule` alerts.
