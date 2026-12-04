1. Title
Lessons from production: Scaling OpenTelemetry and measuring eBPF overhead

2. Source
Author / Organization: Grace Park, Ihyeok Song, and Eunseo Park (STCLab SRE Team) / Cloud Native Computing Foundation (CNCF) Blog
Link: https://www.cncf.io/blog/2026/12/02/lessons-from-production-scaling-opentelemetry-and-measuring-ebpf-overhead/
Date: December 2, 2026

3. One-line Summary
STCLab's SRE team fixed distorted OpenTelemetry RED/service-graph metrics via a two-stage StatefulSet Collector pipeline and benchmarked Cilium Hubble, OTel eBPF Instrumentation (OBI), and Inspektor Gadget inside application cgroups to expose hidden eBPF CPU overhead and socket-queue blind spots.

4. Key Points
- **Multi-writer counter corruption and post-sampling bias**: Scaling gateway OTel Collectors (`3`–`20` replicas) behind a Kubernetes Service caused multiple pods to write identical cumulative counter series without a writer label, tricking Prometheus `rate()` into reporting `6,801` req/s instead of `26.2` req/s; meanwhile, generating span metrics *after* tail sampling skewed RED metrics toward sampled traces rather than served traffic.
- **Two-stage in-pod Collector architecture**: Stage 1 attaches Kubernetes metadata and routes spans by trace ID via a load-balancing exporter to a headless Service; Stage 2 generates service-graph metrics before tail sampling, exports sampled traces to Tempo, and routes span metrics through a second load-balancing exporter keyed by service and span name—with a stable StatefulSet `writer` label summed at query time, bringing span metric rates within `1%` of received spans.
- **Cardinality cleanup**: Logging full object-storage URLs in a span-metrics dimension produced `58,844` series for one service (`20%` of all active production series); keeping only the route cut that dimension to ~`1,200` and reduced total active series by `35%`.
- **Measuring eBPF inside the target cgroup**: Because eBPF probes execute inside application threads, measuring only the agent pod hides the true cost; on a compiled C traffic-control daemon at ~`2,400` req/s, OTel eBPF Instrumentation (OBI) increased container cgroup CPU time per request by `25%` (`41.6` to `51.8 µs`), roughly two-thirds from W3C `traceparent` header tracking, and trace sampling did not reduce probe CPU because hooks still fire on every request.
- **Kernel accept-queue blind spot**: Freezing the daemon with `SIGSTOP` for `13` seconds caused a `10`-second client timeout, yet both OBI and access logs reported a `0.125 ms` `200` response because both start timing at socket `read()`—whereas Inspektor Gadget's TCP tracer caught the `12.6`-second accept-queue stall.
- **On-demand Inspektor Gadget profiling and security**: Under the same load, Inspektor Gadget's TCP tracer added `11%` CPU/request and its CPU profiler added `3%` median (though stripped binaries without frame pointers yielded function names in only `2` of `22` stacks); trimming gadget output cut HolmesGPT agent tokens by `82%`, and production use required privileged debug-pod cleanup, tighter RBAC, and strict parameter validation.
- **Tiered production rollout**: Cilium Hubble (L3/L4) stays always-on everywhere; hot-path core daemons skip continuous OBI (`25%` overhead) while two low-traffic workloads run OBI at ~`1%` of their CPU limit (with a 2-hour time-boxed PR escape hatch); and HolmesGPT invokes the TCP tracer for `60` seconds during incidents.

5. Deep Dive (Structured Understanding)
**Problem**
As STCLab connected its OpenTelemetry + LGTM (Loki, Grafana, Tempo, Mimir) stack to HolmesGPT—an AI alert-investigation agent—inaccurate metrics and uninstrumented C daemons shifted from dashboard annoyances to automated triage hazards. Scaling OTel Collectors corrupted cumulative counters and RED metrics, while adding zero-code eBPF instrumentation risked silently overloading CPU-constrained hot paths or missing kernel-level stalls.

**Approach**
The team combined Collector topology redesign with cgroup-level empirical testing before production rollout:
1. Redesigned the OTel Collector gateway inside StatefulSet pods using two-stage load-balancing exporters (trace-ID routing for tail sampling/service graphs, service+span-name routing for span metrics) and pre-sampling metric generation with an explicit `writer` label.
2. Audited high-cardinality labels (stripping object-storage query/path sprawl to routes and scrubbing session tokens from OBI-captured query strings in the Collector).
3. Benchmarked Cilium Hubble, OBI, and Inspektor Gadget inside the *target daemon's* container cgroup under production CPU limits, and ran deliberate fault tests (`SIGSTOP` freezes and CPU-limit saturation) to map what each signal misses.

**Key Insight**
eBPF instrumentation is neither "free" nor omniscient: its CPU cost lands inside the instrumented workload's own cgroup (so sampling exports does not save CPU), and L7 HTTP tracers that hook socket `read()` miss pre-accept queueing stalls. Accurate observability—especially when consumed by AI agents—requires matching each layer's cost and blind spots to the workload tier.

**Result / Impact**
Span-metric rates converged to within `1%` of received spans, active time-series count dropped `35%`, HolmesGPT's TCP-tracer token usage fell `82%`, and STCLab established a gated production observability model that avoids a `25%` hot-path CPU penalty on its core traffic-control daemon.

6. Why It Matters
- **Reliability / Observability**: Provides concrete, production-verified fixes for two widespread OpenTelemetry pitfalls (multi-replica counter interleaving and post-tail-sampling RED distortion) plus a rigorous methodology for testing instrumentation blind spots (`SIGSTOP` stall injection).
- **Infrastructure & Kubernetes**: Clarifies how eBPF probe overhead actually bills against Kubernetes container CPU limits (`cgroup` throttling and liveness-probe timeouts) rather than the DaemonSet agent's resource budget.
- **AI Engineering / Secure AI**: Highlights an underappreciated prerequisite for AIOps agents like HolmesGPT—bad telemetry or verbose unpruned diagnostic output directly degrades automated root-cause analysis and token budgets.

7. Critical Analysis
- **Single-workload C-daemon baseline**: The `25%` OBI overhead and `11%` TCP-tracer figures were measured on one compiled C daemon at ~`2,400` req/s with W3C `traceparent` header tracking enabled; Go, JVM, or Rust services with different syscall/header profiles or lower request rates may see very different relative cgroup impacts.
- **Collector complexity and hop cost**: Routing spans internally through two load-balancing exporters to a headless Service inside StatefulSet pods adds intra-cluster network serialization, memory pressure, and operational complexity, yet the post does not report Collector CPU/RAM/latency overhead after the split.
- **Missing quantitative incident outcomes**: While the article clearly documents how `SIGSTOP` exposed OBI's socket-`read()` blind spot and how token trimming cut HolmesGPT usage by `82%`, it provides no before/after incident MTTR or false-investigation rates from HolmesGPT in production.

8. Connections
- **Prometheus Multi-Writer Counter Semantics**: Reinforces why distributed stateless metric generators cannot share a single Prometheus counter series—mirroring classic Pushgateway/StatsD aggregation issues where a `pod` or `writer` label is mandatory before `rate()` evaluation.
- **eBPF Tracing vs. Kernel Queue Visibility (`CO-RE`, `tcp_v4_do_rcv`, Accept Queues)**: Connects OBI's `read()`-start blind spot to broader HTTP-proxy/access-log limitations (similar to `nginx` logging response times after request body read rather than SYN/accept queue time), explaining why TCP-level eBPF (`Inspektor Gadget` / `tcplife`) remains necessary for diagnosing CPU throttling and `somaxconn` stalls.
- **Zero-Code Instrumentation Trade-offs**: Contrasts eBPF auto-instrumentation (zero code changes, cgroup CPU tax, binary symbol/frame-pointer dependency for stack profiling) with explicit OTel SDK instrumentation—showing they are complementary tiers rather than drop-in replacements.

9. Keywords
OpenTelemetry, eBPF, Cilium Hubble, Inspektor Gadget, Tail Sampling, Prometheus Cardinality, cgroup CPU Overhead, HolmesGPT, RED Metrics, Kubernetes Observability

10. TL;DR
Scaling OpenTelemetry Collectors behind a Kubernetes Service broke STCLab's rate and RED metrics via multi-writer counter resets and post-sampling metric generation—resolved by a two-stage StatefulSet load-balancing pipeline with an explicit `writer` label and route-level cardinality limits.
Measuring eBPF tools inside the *application's* cgroup showed OTel eBPF Instrumentation (OBI) added `25%` CPU/request on a hot-path C daemon (unaffected by export sampling) and missed `13`-second `SIGSTOP` stalls that only Inspektor Gadget's TCP tracer caught.
In production, STCLab keeps Hubble on everywhere, restricts continuous OBI to low-traffic workloads (`~1%` CPU limit), triggers Inspektor Gadget's TCP tracer for `60` seconds during incidents, and prunes gadget output (`-82%` tokens) so AI agents act on accurate signals.
