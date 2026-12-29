1. Title
Re-architecting GitHub's DNS: Building a simpler, more resilient stack

2. Source
Author / Organization: Fabian Aguilar Gomez (GitHub Engineering, Edge Foundation)
Link: https://blog.github.com/engineering/architecture-optimization/re-architecting-githubs-dns-building-a-simpler-more-resilient-stack/
Date: December 28, 2026

3. One-line Summary
GitHub's Edge Foundation team replaced its fragile three-system internal DNS stack (Unbound, NSD, hidden-primary PowerDNS) with Excelsior—a single-host PowerDNS deployment validated via `dnstap` query shadowing that swaps AXFR/IXFR zone transfers for multi-writer LMDB replication through Lightning Stream over Azure Blob Storage plus an explicit `Zone Updater` for recursor routing.

4. Key Points
- **Why the legacy stack was fragile**: As GitHub expanded from bare-metal data centers into Azure, a single internal lookup crossed three separately operated systems—`Unbound` (recursive resolver/cache), `NSD` (intermediary authoritative server), and `PowerDNS` (hidden primary)—plus Amazon Route 53 and NS1 for public zones. The core failure mode was not individual tools, but ambiguous handoffs and blind synchronization paths across them.
- **Consolidation into Excelsior**: Standardized internal DNS on one product family—`PowerDNS Recursor` (replacing Unbound), `PowerDNS Authoritative Server` (replacing NSD and the hidden primary), and `dnsdist` (DNS-aware traffic management)—shrinking the required footprint to one machine per deployment.
- **Zero-risk production validation with `dnstap`**: Before cutover, `dnstap` duplicated real production DNS queries to Excelsior while the legacy stack continued serving client responses. Comparing shadow outputs exposed behavioral differences, latency, and resource usage under live load without endangering availability.
- **Why GitHub dropped AXFR/IXFR**: Traditional full/incremental zone transfers preserve primary-secondary coupling, require transfer permissions, `NOTIFY`, serial coordination, and explicit server topology, and obscure whether zones are actually up to date.
- **Multi-writer replication via Lightning Stream + LMDB**: Every Excelsior host runs the same authoritative stack and syncs local PowerDNS `LMDB` databases (including DNSSEC keys) via `Lightning Stream` snapshots stored in shared object storage—removing server-to-server transfers and making each host independently usable.
- **Azure support contributed upstream**: Because Lightning Stream originally targeted S3-compatible storage, GitHub contributed an Azure Blob Storage backend upstream to `Simpleblob` (PowerDNS's Go object-storage interface library) and integrated it into Lightning Stream rather than carrying an internal fork.
- **Storage off the hot query path**: Azure Blob Storage acts purely as a durable coordination point; every host serves queries directly from its local `LMDB` database and keeps answering during temporary storage outages.
- **Explicit recursor sync via `Zone Updater`**: A dedicated service polls the PowerDNS Authoritative REST API, diffs available zones against the recursor's configuration, and rewrites `forward-zones` on additions or removals—cleanly separating *data distribution* (`Lightning Stream`) from *query routing* (`Zone Updater`).

5. Deep Dive (Structured Understanding)
Problem
GitHub's legacy internal DNS pipeline chained three distinct DNS implementations (`Unbound` -> `NSD` -> hidden-primary `PowerDNS`) connected by AXFR/IXFR zone transfers. As infrastructure grew across bare metal and Azure, incidents became difficult to diagnose because failures in caching, intermediary serving, authoritative storage, or zone-transfer sync looked identical—and operators lacked visibility into zone freshness.

Approach
1. **Collapse unnecessary system boundaries**: Unify recursive resolution, authoritative serving, and traffic management inside PowerDNS (`Recursor`, `Authoritative`, `dnsdist`) on a single machine per deployment, eliminating cross-vendor handoffs.
2. **Replace hierarchical transfers with symmetric local state**: Run identical hosts backed by local `LMDB` databases replicated through `Lightning Stream` and Azure Blob Storage (contributed upstream via `Simpleblob`), moving DNSSEC keys and authoritative state together while keeping Blob Storage off the serving path.
3. **Decouple routing updates and validate via shadowing**: Use `Zone Updater` to keep recursor `forward-zones` aligned with the local Authoritative REST API, and prove correctness under production load using `dnstap` query shadowing before switching live traffic.

Key Insight
Simplifying DNS resilience comes from separating three concerns that legacy architectures tangle together: *local query serving* (reads from local `LMDB`, immune to storage outages), *state replication* (symmetric, eventually consistent object-storage snapshots instead of brittle primary-secondary AXFR/IXFR), and *query-path routing* (explicit API-driven `forward-zones` updates).

Result / Impact
Excelsior cut GitHub's internal DNS footprint to one consolidated host per deployment, removed primary-secondary transfer dependencies, eliminated the need for a permanent Lightning Stream fork by upstreaming Azure support to `Simpleblob`, and enabled safe, data-driven cutover validated against live production traffic.

6. Why It Matters
- **Infrastructure & Reliability**: Demonstrates how replacing coupled primary-secondary replication (`AXFR`/`IXFR`) with symmetric object-storage-backed snapshots (`LMDB` + `Lightning Stream`) removes single-primary failure modes and keeps DNS serving available during storage blips.
- **Cloud / DevOps**: Shows a pragmatic multi-cloud open-source pattern—instead of rewriting tooling or maintaining an internal fork for Azure Blob Storage, GitHub added an Azure adapter to the shared `Simpleblob` abstraction layer.
- **Platform Engineering**: Reinforces `dnstap` query shadowing as a low-risk, high-confidence migration blueprint for critical stateful/stateless infrastructure cutovers where synthetic tests miss production edge cases.

7. Critical Analysis
- **Embedded charts lack textual metrics**: The post references "Shadowing metrics" and "Average record propagation speed" as images without providing concrete numbers in text (QPS, p50/p99 latency deltas, mismatch counts, or propagation time in seconds).
- **Public DNS complexity remains unaddressed**: The "Initial problem" section specifically highlights synchronizing Amazon Route 53 and NS1 for internet-facing zones, yet Excelsior addresses internal DNS—leaving unclear whether public multi-provider DNS sync saw any companion redesign.
- **Operational details of `Lightning Stream` and `Zone Updater` omitted**: The article does not detail snapshot conflict-resolution semantics in multi-writer `LMDB` merges, garbage collection/snapshot compaction cost on Azure Blob Storage, `Zone Updater` polling intervals, or how partial/corrupt zone lists are guarded against accidentally stripping `forward-zones`.
- **Single-machine consolidation trade-off**: Putting `Recursor`, `Authoritative`, and `dnsdist` on one host simplifies deployment and removes network handoffs, though it concentrates resource contention and blast radius on that node if misconfigured—mitigated by running symmetric independent hosts.

8. Connections
- **Object Storage as a Replication Backbone (Litestream / WarpStream / Tempo)**: Mirrors the broader cloud-native shift away from bespoke node-to-node replication protocols (`AXFR`/`IXFR`, peer gossip) toward local embedded databases (`LMDB`, `SQLite`) asynchronously checkpointed to durable object storage (S3/Azure Blob), keeping storage off the latency-critical read path.
- **Traffic Shadowing for Safe Migrations (`dnstap` / Envoy / Diffy)**: Applies the same dark-launch validation principle used in HTTP proxies and service meshes to UDP/TCP DNS—replaying real client queries asynchronously to verify parity before shifting authoritative traffic.
- **Upstream-First Infrastructure Engineering**: Contributing Azure Blob support to `Simpleblob` rather than forking `Lightning Stream` follows the same maintainability discipline that reduces long-term patch debt during cloud migrations.

9. Keywords
GitHub, DNS, PowerDNS, Lightning Stream, LMDB, dnstap, Azure Blob Storage, AXFR/IXFR, Simpleblob, dnsdist, Infrastructure Resilience, Traffic Shadowing

10. TL;DR
GitHub's Edge Foundation team replaced its fragile three-system internal DNS stack (`Unbound` + `NSD` + hidden-primary `PowerDNS`) with Excelsior, consolidating `PowerDNS Recursor`, `PowerDNS Authoritative`, and `dnsdist` onto one host per deployment after validating parity on live traffic via `dnstap` query shadowing.
Instead of primary-secondary `AXFR`/`IXFR` zone transfers, every host serves from a local `LMDB` database kept eventually consistent by `Lightning Stream` snapshots in Azure Blob Storage (contributed upstream via `Simpleblob`)—keeping Blob Storage completely off the hot query path.
A dedicated `Zone Updater` polls the Authoritative REST API to sync recursor `forward-zones` explicitly, though the post omits textual propagation/latency numbers, multi-writer conflict edge cases, and whether public Route 53/NS1 sync changed.
