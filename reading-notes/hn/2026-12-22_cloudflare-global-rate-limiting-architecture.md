1. Title
Introducing global rate limiting

2. Source
Author / Organization: Andrew Jeffery, Andrei Berlin, and Daniele Molteni (Cloudflare)
Link: https://blog.cloudflare.com/global-rate-limiting/
Date: December 21, 2026

3. One-line Summary
Cloudflare built global rate limiting across 340+ data centers without replicating tens of billions of counters by discovering that ~99% of keys stay local, promoting only multi-DC key-hash fingerprints, and asynchronously aggregating deltas through a three-tier push hierarchy with local fallback.

4. Key Points
- **Why per-datacenter limits break down**: Anycast keeps IP-based traffic largely pinned to one PoP over minute-scale windows, but non-IP characteristics (API keys, session IDs, headers, or paths) arrive across multiple data centers simultaneously—letting distributed traffic exceed an origin's global limit while staying under every individual DC's local threshold.
- **Data-driven pruning (~99% locality)**: Sampled request analytics (checked with both pessimistic and optimistic estimates across 10-minute and 12-hour windows) showed that ~99% of active counters are incremented in only a single data center. Keys seen in 2 DCs are >100x fewer, and keys seen in 3 DCs are roughly 10x fewer again.
- **Discovery beats prediction**: Cloudflare initially tried predicting which counters would turn global, which created hard-to-explain edge cases and capacity surprises. It switched to a lightweight discovery service that collects small key-hash fingerprints globally and promotes a key for replication only when a second DC reports the same hash.
- **Benign hash collisions**: Because fingerprints govern *whether to replicate* rather than *whether to block*, hash collisions are non-catastrophic—they only cause extra replication of unaffected counters without hurting enforcement accuracy.
- **Three-tier push-based replication**: Replicating every promoted counter directly across 340+ DCs would waste bandwidth and overload heterogeneous edge hardware. Instead, an in-process tier in Cloudflare's request proxy (`FL2`) pushes deltas to a data-center tier, which aggregates upward to a regional tier communicating peer-to-peer; lower tiers subscribe with backpressure.
- **In-memory storage with expiration-aware caching**: The new replication system stays fully in memory, balancing tight RAM budgets under high load with a cache policy informed by each counter's expiration time.
- **Low-latency evaluation with safe fallback**: Requests are evaluated locally against the latest synced global total (no cross-region round trip on the hot path). Each DC also checks its local count directly so sudden single-DC bursts or coordination delays fall back cleanly—guaranteeing enforcement is never weaker than per-DC rate limiting.
- **Current scope and API**: Currently in early access for Advanced Rate Limiting (enabled by removing `cf.colo.id` from the rule's `characteristics` field or ticking the dashboard box). Supports all fields except `ip.src` and `cf.unique_visitor_id`, with Workers support planned longer term.

5. Deep Dive (Structured Understanding)
Problem
Running exact global rate limits across 340+ anycast data centers serving 500+ Tbps with tens of billions of active counters appears prohibitively expensive if every counter must synchronize globally—yet leaving rate limiting isolated per DC breaks origin protection whenever an API key, session ID, or path is hit from multiple regions at once.

Approach
1. **Measure locality before designing replication**: Use sampled analytics across 10-minute and 12-hour windows to confirm that ~99% of counters never leave a single DC, turning a global replication problem into a sparse-key discovery problem (~1% of keys).
2. **Detect multi-DC keys lazily via fingerprints**: Have each DC forward compact key hashes to a central discovery tier that records reporting DCs and broadcasts promotion notices once a hash appears in more than one DC—avoiding fragile predictive heuristics.
3. **Sync only promoted keys asynchronously through a hierarchy**: Aggregate delta updates bottom-up (`FL2` in-process proxy -> data center -> peer-to-peer region tier) with backpressure and expiration-aware in-memory eviction, while retaining local per-DC threshold checks as an immediate bound and outage fallback.

Key Insight
At global edge scale, the hardest part of distributed rate limiting is not counting—it is *avoiding* replicating the 99% of counters that are strictly local. Decoupling cheap, collision-tolerant *multi-region discovery* from tiered, asynchronous *delta replication* makes global enforcement practical with zero hot-path cross-region latency.

Result / Impact
Customers can define a single global threshold tied to actual origin capacity for non-IP keys across 340+ data centers instead of guessing per-DC limits by trial and error, while Cloudflare keeps edge CPU, memory, and bandwidth bounded across heterogeneous hardware.

6. Why It Matters
- **Distributed Systems**: A textbook case study in exploiting extreme skew (~99% single-location keys) to avoid broadcast-style replication, paired with a clean separation between a collision-tolerant control plane (fingerprint discovery) and an eventually consistent data plane (tiered delta sync).
- **Reliability & Security**: Demonstrates graceful degradation for security enforcement—evaluating asynchronously against cached global totals plus local thresholds ensures partitions or coordination lag never drop below legacy per-DC protection.
- **Backend & Platform Engineering**: Gives teams designing API gateways or multi-region SaaS quota systems a concrete blueprint for avoiding synchronous Redis/consensus round trips on every request while still protecting origins from geographically distributed traffic.

7. Critical Analysis
- **No quantitative lag or cost numbers**: While the post explains the asynchronous replication trade-off clearly, it omits measured p50/p99 propagation lag, overshoot bounds during sharp multi-DC spikes, discovery-service memory/bandwidth footprint, and how long it takes to promote a newly multi-DC key.
- **Discovery overhead remains an open scaling challenge**: The "What's next" section candidly notes that high-cardinality keys (session IDs, API keys) still force the discovery service to fingerprint huge volumes of keys that never turn global—a key hurdle before general availability.
- **Eventual consistency vs. strict billing/quota enforcement**: Because global counting is asynchronous with a propagation window, this design suits *abuse/origin protection* rather than strict financial metering or exact-once quota enforcement where zero overshoot is mandatory.
- **No counter-structure detail**: The post mentions reusing the existing sliding-window algorithm and pushing "delta updates," but does not explain exact CRDT/merge semantics, deduplication on retry, or clock-skew handling across DCs.

8. Connections
- **Sparse Global State / Lazy Promotion**: Mirrors distributed-caching and CDN architectures that keep cold/local objects edge-resident and promote only hot or cross-region keys into shared tiers—similar in spirit to Bloom-filter/Count-Min Sketch heavy-hitter detection where false positives cost extra work rather than incorrectness.
- **Eventually Consistent Rate Limiting (CRDT / Delta-State Counters)**: Builds on the standard trade-off seen in Envoy global rate limiting and multi-region API gateways: choosing bounded overshoot with local latency over synchronous global consensus (Raft/Paxos) on every HTTP request.
- **Graceful Fail-Local Degradation**: Parallels circuit-breaker and local-quota fallback patterns in service meshes, where losing the central coordination tier degrades cleanly to per-node/per-zone limits rather than failing open or stalling traffic.

9. Keywords
Global Rate Limiting, Distributed Systems, Distributed Counters, Anycast, Tiered Replication, Edge Computing, Backpressure, Eventual Consistency, Cloudflare, WAF

10. TL;DR
Cloudflare launched early-access global rate limiting across 340+ data centers for non-IP keys (API keys, sessions, headers) so distributed requests can no longer bypass per-DC limits.
Because ~99% of tens of billions of active counters only ever hit one data center, Cloudflare uses a collision-tolerant key-hash discovery service to promote only multi-DC keys (~1%), then replicates deltas asynchronously through a three-tier push hierarchy (`FL2` proxy -> DC -> peer-to-peer region).
Local evaluation keeps hot-path latency low and falls back to per-DC thresholds during spikes or outages, though high-cardinality fingerprinting overhead and exact propagation-lag numbers remain open work toward general availability.
