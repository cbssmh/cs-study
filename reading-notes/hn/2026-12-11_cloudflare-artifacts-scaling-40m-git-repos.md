1. Title
What we learned from scaling Git to 40 million repos in 3 months

2. Source
Author / Organization: Dina Kozlov, Zebulon Piasecki, and Dhruvil Moradiya (Cloudflare)
Link: https://blog.cloudflare.com/scaling-artifacts-to-40-million-repos/
Date: December 10, 2026

3. One-line Summary
Cloudflare scaled Artifacts past 40 million Git repositories by isolating each repository inside its own SQLite-backed Durable Object and rewriting its Zig/Wasm Git engine into streaming TypeScript (`gitty-js`) within a 128 MB memory budget.

4. Key Points
- **Agent-era workload shape**: Over 90 days, Cloudflare Artifacts grew roughly 5x to more than 40 million repositories, with over 500,000 repos created daily (peaking at 750,000/day), over 60,000 forks/day, and a median repository size of about 120 KB.
- **Dual access pattern**: While coding agents inside sandboxes use standard `git clone` and `git push`, host applications increasingly bypass containers via direct API and Workers binding reads (`readFile`, `readTree`, `readCommit`), which grew over 200x since early September to 30+ million operations/day at ~42 ms p50.
- **Per-repo scoped authentication**: To prevent compromised sandboxes or agents from accessing unrelated projects, Artifacts issues short-lived, single-repository tokens—minting hundreds of millions per month as its second-busiest operation after reads.
- **One Durable Object per repository**: Backing each repository with a dedicated single-threaded Durable Object and embedded SQLite database isolates noisy neighbors, serializes concurrent branch pushes without an external lock service, eliminates idle compute costs, and supports EU/US namespace data residency.
- **Hybrid SQLite layout and atomic push staging**: Artifacts stores raw compressed Git objects alongside structured SQL tables for commits, trees, and history; incoming `git push` packfiles stream directly into SQLite as hidden rows in small batches and are flipped to visible only after full verification.
- **Zig/Wasm to TypeScript rewrite (`gitty-js`)**: Originally written in Zig (~100 KB Wasm binary) to fit Durable Objects' 128 MB RAM limit, the Git engine was rewritten in TypeScript around Web Streams, chunked decompression, `AsyncLocalStorage` staging IDs, and event-loop yielding so reads interleave with large pushes.
- **Zero-migration rollout**: Because `gitty-js` reused the existing Zig engine's core object and ref tables with only additive schema changes, Cloudflare rolled it out behind a per-operation feature flag across tens of millions of repositories without a data migration.
- **GA additions**: The GA release adds local development with full lifecycle event emission, a shallow-fork API that copies a single commit's tree without history, and a Workers free tier (1,000 ops/day, 100 MB total storage, up to 32 MB per repo).

5. Deep Dive (Structured Understanding)
Problem
Traditional Git hosting architectures optimize for large, long-lived monorepos backed by shared fileservers or dedicated containers. When platforms and AI coding agents instead create hundreds of thousands of small, short-lived repositories per day, keeping warm containers or fileservers per repo is too slow and costly, long-lived broad credentials create lateral-movement risk, and booting a sandbox just to inspect a file adds unnecessary latency.

Approach
1. **Per-repo actor + embedded storage**: Map every repository to a single Durable Object with an embedded SQLite database, giving each repo isolated compute, built-in write serialization for branch updates, and zero idle compute cost.
2. **Dual-representation storage**: Persist raw compressed Git objects for standard Git protocol clients alongside indexed SQL tables (`commits`, `trees`, `history`) so direct API calls can serve file and tree reads in ~42 ms p50 without unpacking blobs or starting a container.
3. **End-to-end streaming engine**: Replace the initial Zig/Wasm engine (`gitty`) with a pure TypeScript streaming engine (`gitty-js`) that processes packfiles chunk by chunk over Web Streams, stores base objects using the client's already-compressed bytes, stages uncommitted push rows as hidden via `AsyncLocalStorage`, and writes clone object lists to SQLite rather than buffering them in RAM.

Key Insight
Staying within a tight per-isolate memory ceiling (128 MB) depended more on end-to-end streaming architecture than on systems-language manual memory management; once push and clone paths stream directly to and from embedded SQLite, memory usage scales with single-object size rather than total repository or packfile size, allowing a single-language TypeScript stack.

Result / Impact
Artifacts reached General Availability serving ~1.5 billion operations per month across 40+ million repositories in a unified TypeScript codebase, while enabling new workflows like shallow forks and local event-driven testing.

6. Why It Matters
- **Distributed Systems & Databases**: Demonstrates a practical multi-tenant "one database per tenant/entity" actor pattern using embedded SQLite inside Durable Objects, trading centralized lock managers and shared-storage contention for single-threaded per-object serialization.
- **Backend & Platform Engineering**: Highlights how AI-agent workflows invert Git scaling assumptions—shifting bottlenecks from monorepo `git status`/merge contention to high-rate repo provisioning, short-lived scoped auth, and sub-50 ms containerless read APIs.
- **Infrastructure & Security / DevSecOps**: Shows why ephemeral, single-repo credential scoping and shallow history-free forks are becoming foundational primitives for isolating untrusted or autonomous coding sandboxes.

7. Critical Analysis
- **Missing packfile and GC details**: The post explains that base objects are stored as compressed bytes sent by the client, but omits how delta-compressed objects, repacking, garbage collection after force-pushes/deletes, or large single blobs (>128 MB) are handled inside the 128 MB Durable Object memory budget.
- **Workload bias**: A median repo size of 120 KB and 32 MB free-tier per-repo cap show that this architecture is tuned for small, template-forked, or agent-session repositories; its performance and cost profile on multi-gigabyte monorepos with deep histories is not demonstrated.
- **No comparative benchmarks**: Aside from the ~42 ms p50 figure for direct API reads, the post does not provide latency, throughput, or memory-utilization comparisons between the old Zig/Wasm `gitty` engine and the new TypeScript `gitty-js` engine.
- **Product-launch framing**: Because the post accompanies a GA and free-tier announcement, growth metrics ("5x in 90 days") reflect early platform adoption rather than independent stress-test benchmarks across diverse Git workloads.

8. Connections
- **Actor Model + Embedded SQLite (Turso / LiteFS / Orleans)**: Backing each repository with a single-threaded Durable Object and local SQLite mirrors the broader shift toward co-locating state and compute per tenant to eliminate cross-tenant lock contention and network hops during tree/graph traversal.
- **Dual-Door Storage (Protocol Compatibility + Direct API)**: Maintaining raw Git pack objects alongside indexed SQL tables resembles lakehouse and search architectures where a canonical format supports standard tools while secondary indexes power low-latency programmatic queries.
- **Capability-Based Least Privilege for AI Agents**: Minting hundreds of millions of short-lived, single-repo tokens applies capability-security principles to agent sandboxes, replacing ambient SSH keys or PATs with narrow, session-bound authorization.
- **Wasm vs. Managed Runtime Trade-offs**: The move from Zig/Wasm to streaming TypeScript echoes real-world systems lessons where I/O streaming and avoiding unnecessary memory buffering outweigh language-level manual memory control for I/O-bound protocol servers.

9. Keywords
Cloudflare Artifacts, Durable Objects, SQLite, Git Hosting, TypeScript, WebAssembly, End-to-End Streaming, Multi-Tenant Architecture, Scoped Tokens, AI Coding Agents

10. TL;DR
Cloudflare Artifacts scaled to 40+ million repositories—driven by AI agents and on-demand platforms creating 500,000+ small repos per day—by mapping each repo to an isolated, SQLite-backed Durable Object.
Storing raw Git objects alongside SQL-indexed commit and tree tables enables ~42 ms p50 containerless API reads, while single-threaded execution serializes concurrent pushes without external locks.
Rewriting the Git engine from Zig/Wasm to streaming TypeScript (`gitty-js`) stayed within the 128 MB RAM limit and unified the codebase without migrating existing data, though details on delta repacking and large-repo behavior remain unaddressed.
