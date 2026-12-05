1. Title
Fair and adaptive admission control for multi-tenant systems

2. Source
Author / Organization: Jiaying Wang, Gaurav Nanda, and Darci Peoples / Databricks Blog
Link: https://www.databricks.com/blog/fair-and-adaptive-admission-control-multi-tenant-systems
Date: December 4, 2026

3. One-line Summary
Databricks built Adaptive Admission Control (AAC) into its unified RPC framework—combining JVM scheduling-delay feedback, CoDel-style fair queuing, and Request Scoped Executors—to isolate noisy tenants and raise non-offending tenant availability from `91.43%` to `99.79%` during overload without manual tuning.

4. Key Points
- **Why static rate and concurrency limits fail**: Rate limits count requests rather than execution cost (one expensive query can saturate a server before hitting request limits), while fixed concurrency limits cannot shrink during GC pauses, CPU throttling, or slow downstream calls—and unnecessarily reject traffic when pods still have spare capacity.
- **Four design principles**: AAC is built around tenant fairness, real-time in-process reaction (no centralized network calls), zero-configuration defaults for service owners, and work conservation (no throttling while a server is healthy).
- **Four-component architecture**: A background **Hiccup Sampler** measures JVM scheduling delays every few milliseconds to tune the active concurrency limit; an **Admission Controller** (semaphore) admits requests immediately when permits exist; a **Load Shedding Controller** queues overflow into a fair priority queue; and a **Request Scoped Executor (RSE)** executes each admitted request serially over an unbounded cached thread pool.
- **CoDel-inspired queue draining and fairness**: Queued requests are prioritized by a fairness identity (`RPC method + tenant ID`), recent/active resource consumption, and workload priority; inspired by CoDel, AAC shortens queue wait timeouts when the queue has not drained recently so doomed requests fail fast.
- **Elastic threading contract**: By running blocking handlers (and async callbacks) serially inside a per-request RSE over an unbounded cached pool, active request-processing threads never exceed the adaptive concurrency limit, while admitted requests never stall waiting for a thread—though custom user thread pools inside handlers remain outside AAC's count.
- **Noisy-tenant overload case study**: Comparing two similar single-tenant overload incidents on an early-request-path service before and after AAC, non-offending tenant availability rose from `91.43%` to `99.79%` and their `p90` latency dropped from `327 ms` to `52 ms`.
- **Traffic-spike elasticity case study**: During a sudden surge on a critical endpoint where pods remained healthy, AAC dynamically raised maximum concurrency from ~`100` to `750` requests per pod—sustaining `> 300` active requests per pod without false rejections or latency degradation on unrelated endpoints.
- **Cross-language rollout**: AAC is enabled by default for JVM services (including Model Serving, AI Gateway, and Genie) and has recently been extended to Rust, Go, and Python services (such as AI Functions).

5. Deep Dive (Structured Understanding)
**Problem**
In shared multi-tenant microservices, distributed rate limits at the edge cannot see per-replica health (GC pauses, CPU throttling, noisy nodes) or wide variance in per-request cost, while static per-server concurrency caps either underutilize healthy pods during bursts or allow a single noisy tenant to fill queues and cause cascading failures.

**Approach**
Databricks embedded Adaptive Admission Control (AAC) directly into its unified RPC layer:
1. **Health-driven limit tuning**: Instead of tuning static thread pools per service, the Hiccup Sampler watches JVM scheduling delays over a rolling window and shrinks or expands the Admission Controller's permit count automatically.
2. **Fairness-aware CoDel queuing**: When permits are exhausted, the Load Shedding Controller ranks waiting requests by tenant+method recent usage and traffic priority, shedding stale queued requests earlier when queue draining stalls.
3. **Bounded elastic execution**: Each admitted request runs through a single-threaded Request Scoped Executor backed by a direct-handoff cached pool, tying OS thread count directly to the adaptive concurrency limit without thread-pool starvation.

**Key Insight**
Thread pools, concurrency limits, and tenant fairness cannot be solved as separate knobs: decoupling thread creation (unbounded cached pool) from concurrency admission (a health-driven semaphore + per-request serial RSE) lets a process expand elastically during healthy bursts and shed *specific offending tenants* the millisecond local scheduling delays appear.

**Result / Impact**
Deploying AAC by default across the RPC framework eliminated manual per-service thread-pool tuning, preserved `99.79%` availability (`52 ms` `p90` vs. `327 ms`) for innocent tenants under single-tenant overload, and safely absorbed `3x+` static-limit traffic spikes without shedding healthy traffic.

6. Why It Matters
- **Distributed Systems & Backend Engineering**: Synthesizes foundational load-shedding ideas (LinkedIn Hodor, Netflix concurrency-limits, WeChat DAGOR, Meta CoDel, Uber Cinnamon) into a cohesive, zero-config RPC middleware pattern applicable to any multi-tenant platform.
- **Reliability / Observability**: Demonstrates how OS/JVM scheduling delay ("hiccups") serves as a universal, workload-agnostic leading indicator of saturation—catching CPU throttling and GC pressure before request queues spiral into cascading retries.
- **Platform Engineering**: Shows the leverage of placing reliability primitives inside a unified RPC framework rather than asking individual service teams to size queues and thread pools manually.

7. Critical Analysis
- **Missing algorithmic parameters and non-JVM details**: The post omits exact thresholds, window sizes, AIMD/step rates used by the Hiccup Sampler, how "recent and active resource usage" is weighted against traffic priority, and how the Hiccup Sampler translates to Rust, Go, and Python services (which lack JVM safepoint/GC hiccup mechanics).
- **Observational before/after incidents**: Both production case studies compare two separate real-world incidents rather than controlled A/B replays, so differences in traffic shape or concurrent platform state cannot be fully ruled out.
- **Bypass risks and thread-pool caveats**: The authors candidly note that RSE concurrency bounding is a framework contract rather than runtime enforcement—handlers that spawn their own internal thread pools for intra-request parallelism bypass AAC's concurrency accounting, and an unbounded cached pool can still spike thread creation if AAC's limit expands rapidly on blocking handlers.

8. Connections
- **Lineage of Adaptive Load Shedding (Hodor, Netflix, DAGOR, CoDel, Cinnamon)**: Directly extends LinkedIn's Hodor (scheduling-delay signals), Meta's CoDel queue-sojourn shedding, WeChat's DAGOR (propagated request priority), and parallels Uber's Cinnamon in combining local health feedback with tenant-level fairness.
- **Virtual Threads / Structured Concurrency vs. RSE**: On JVM 21+, the Request Scoped Executor pattern (multiplexing per-request serial execution over a shared pool so blocking handlers don't require pre-sized static pools) addresses the same thread-pool sizing pain that virtual threads target, while still enforcing strict adaptive concurrency bounds.
- **Complementary Edge Rate Limiting**: Pairs local, real-time replica protection (AAC) with distributed edge rate limiting—confirming that global token buckets handle macro quotas while in-process admission control handles micro-bursts, heterogeneous query cost, and single-replica degradation.

9. Keywords
Adaptive Admission Control, Multi-Tenant Fairness, Load Shedding, CoDel, JVM Hiccup Sampler, Concurrency Control, RPC Framework, Request Scoped Executor, Cascading Failures, Databricks

10. TL;DR
Because static rate and concurrency limits ignore per-request cost and replica health, Databricks built zero-config Adaptive Admission Control (AAC) directly into its unified RPC framework.
AAC uses JVM scheduling delays to dynamically tune an admission semaphore, enforces tenant+method fairness in a CoDel-style load-shedding queue, and binds thread usage to admitted concurrency via per-request serial Request Scoped Executors.
In production, AAC raised non-offending tenant availability during overload from `91.43%` to `99.79%` (`p90` `327 ms` to `52 ms`) and scaled healthy pods past `300` active requests without manual tuning—though custom intra-request thread pools still bypass its accounting.
