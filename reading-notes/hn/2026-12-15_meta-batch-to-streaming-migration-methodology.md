1. Title
From Batch to Streaming: Reusing a Migration Methodology at Meta Scale

2. Source
Author / Organization: Zihao Tao, Morteza Hamzi, Weijia Deng, Brock M, Henry Hu, and Jack Hsueh (Meta)
Link: https://engineering.fb.com/2026/12/14/data-infrastructure/from-batch-to-streaming-reusing-a-migration-methodology-at-meta-scale/
Date: December 14, 2026

3. One-line Summary
Meta adapted its three-phase batch migration methodology to move hundreds of stateful `XStream` ads-ranking pipelines from remote `ZippyDB` state to local `RocksDB` storage without downtime by using event-time cutovers, near-instant statistical equivalence checks, and backup-backed rollback replays.

4. Key Points
- **Motivation for moving state locally**: Stateful `XStream` ads-ranking pipelines previously stored user engagement state in `ZippyDB` (Meta's remote distributed key-value store), incurring network round-trips per lookup/update and peak-provisioned per-shard capacity; moving state to local disk via `RocksDB` with periodic cloud backups exploits stream-processing locality and cuts storage overhead.
- **Five differences from batch migrations**: Continuous streaming pipelines have no daily/hourly finish line, never stay in exact lockstep (often lagging by seconds), require one-week to one-month warm-up windows to populate history, cannot be judged solely by job health status, and span heterogeneous sink and time-stamping semantics.
- **Three-phase reversible lifecycle**: Every pipeline moved through `Shadow` (new copy runs in parallel), `Reverse Shadow` (new copy serves writes while original runs as a dry-run), and `Cleanup` (retiring the original after a week of clean production operation—the only irreversible step).
- **Event-time cutover boundary**: Rather than switching by wall-clock time, both pipelines filter outputs against a shared event-time cutover: the original writes windows ending at or before cutover, and the new pipeline writes windows ending at or after it, eliminating skipped data regardless of processing lag.
- **Correctness without exact matching**: Instead of requiring 100% table equality, the checker compares values only where both pipelines wrote the same user at nearly the same instant (allowing up to 2% hourly divergence based on a 30-day healthy baseline where 98.5% of checks stayed under 2% and 99.7% of users matched), paired with coverage (>99.7%) and write-volume checks.
- **Explicit "no verdict" state**: Sparse pipelines or short windows can produce empty comparison sets that would trivially pass equality checks; Meta therefore made "not enough data" an explicit verdict and fell back to full-day and multi-day checks on delayed complete logs (which arrive two days late vs. 90-minute fast logs).
- **Safe rollback with backfill repair**: Before cutover, the original pipeline copies state to a shared backup pool for at least one full history window; on rollback, the original resumes live writes immediately while a temporary backfill job replays post-cutover events from the backup to overwrite stale values written by the new pipeline.

5. Deep Dive (Structured Understanding)
Problem
Migrating hundreds of live, stateful streaming pipelines powering Meta's ads-ranking signals from remote `ZippyDB` state to local `RocksDB` storage carries a primary risk of silent data corruption rather than crashes. Unlike batch jobs that produce discrete daily tables suitable for exact diffing, streaming pipelines run continuously, drift by seconds or minutes relative to each other, and require up to a month to warm up stateful windows.

Approach
1. **Batch-planned three-phase lifecycle**: Group pipelines by type and history window length (1 week to 1 month), starting with smallest pipelines first, and gate transitions (`Shadow -> Reverse Shadow -> Cleanup`) via CLI automation and a shared status dashboard.
2. **Event-time handoff and dry-run retention**: Partition writes at an event-time boundary so every window has a deterministic owner (with deliberate single-point overlap at the cutover that self-corrects on the next full-window user update), while keeping the original pipeline warm in dry-run mode for at least a week.
3. **Statistical equivalence + stateful rollback**: Gate promotions using near-instant value comparisons (2% hourly threshold), presence/coverage checks, write-volume monitoring, and minimum-sample "no verdict" guards; protect rollbacks by snapshotting pre-cutover state into a backup pool and replaying missed events via backfill if a rollback occurs.

Key Insight
When migrating continuous stateful systems, exact output equality and wall-clock cutovers fail because live pipelines are never synchronized; decoupling correctness into event-time ownership, near-instant statistical agreement, and explicit "no verdict" thresholds preserves zero-downtime safety while keeping the outer migration lifecycle reusable across both batch and streaming domains.

Result / Impact
Meta migrated its stateful ads-ranking pipelines onto local `RocksDB` state without downtime, and distilled the shared orchestration logic—batches, staged gates, record-then-confirm state transitions, dashboards, and one-command rollbacks—into a blueprint for a reusable company-wide migration framework where each new system supplies only promotion criteria, forward transitions, and rollback handlers.

6. Why It Matters
- **Distributed Systems & Databases**: Illustrates the architectural shift from remote shared key-value state (`ZippyDB`) to co-located embedded storage (`RocksDB` + cloud backups) for high-locality stream processing, alongside the operational mechanics of zero-downtime stateful cutovers.
- **Reliability / Observability**: Highlights two widely applicable verification pitfalls: naive exact-diffing creates false alarms in asynchronous systems, and comparing empty or sparse windows creates false passes unless "no verdict" is modeled explicitly.
- **Platform Engineering**: Demonstrates how to separate invariant migration control-plane primitives (staged rollouts, record-then-confirm state machines, dry-run retention, and one-command rollback) from domain-specific data-validation logic.

7. Critical Analysis
- **Missing concrete resource and latency numbers**: While the post motivates the migration around `ZippyDB` network overhead and reserved shard capacity, it does not report before-and-after storage savings, p99 latency improvements, or recovery-time numbers for `RocksDB` cloud-backup restores on machine failure.
- **Last-write-wins assumption at cutover**: Meta notes that around the cutover boundary, a lagging original pipeline can overwrite a newer write from the new pipeline, relying on subsequent full-window recomputations per user to self-correct; systems that perform incremental deltas rather than full-window recomputes could not safely rely on this property.
- **Scale-specific infrastructure dependencies**: The validation architecture assumes access to both a 90-minute fast log and a two-day-delayed complete log, as well as sufficient spare capacity to double-run stateful pipelines (plus backup storage) for weeks during warm-up and reverse shadow.

8. Connections
- **Flink / Kafka Streams Local State (`RocksDB` + Changelog Backups)**: Meta's `XStream` shift from remote `ZippyDB` to local `RocksDB` with periodic cloud backups mirrors the standard stream-processing architecture popularized by Apache Flink and Kafka Streams to eliminate per-record network I/O.
- **Watermark / Event-Time Processing Semantics**: Using event time ("postmark") rather than wall-clock time to split ownership between old and new pipelines applies classic streaming watermark semantics to operational cutovers, ensuring processing lag does not drop or duplicate logical windows.
- **Two-Phase / Shadow Migration Frameworks**: The reusable "record-then-confirm" state machine and `Shadow -> Reverse Shadow -> Cleanup` pattern parallels large-scale database and payment-ledger migrations (such as Stripe's dual-write/shadow-read patterns), where irreversible cleanup is deferred until live production parity is proven.

9. Keywords
Stream Processing, Batch-to-Streaming Migration, Meta XStream, RocksDB, ZippyDB, Shadow Traffic, Event-Time Cutover, Statistical Equivalence, Stateful Rollback, Data Infrastructure

10. TL;DR
Meta migrated hundreds of stateful `XStream` ads-ranking pipelines from remote `ZippyDB` state to local `RocksDB` storage with cloud backups using a three-phase `Shadow -> Reverse Shadow -> Cleanup` lifecycle.
Because live streaming pipelines lag by seconds and never match instantaneously, Meta used event-time cutovers, near-instant statistical checks (<=2% hourly divergence plus coverage and explicit "no verdict" guards), and pre-cutover state backups with backfill replay for safe rollbacks.
Comparing this effort with its earlier batch ingestion migration led Meta to design a reusable record-then-confirm migration framework where new teams only implement promotion criteria, transition steps, and rollback handlers.
