1. Title
Nightmare mode: simulating disk failures

2. Source
Author / Organization: Anjana Ratnayake and Teymour Aldridge / Antithesis
Link: https://antithesis.com/blog/2026/nightmare-mode/
Date: November 24, 2026

3. One-line Summary
Antithesis built Amnesia, a Rust in-memory FUSE filesystem paired with its fuzzer, to inject correlated power losses, `fsyncgate`-style `EIO` cache side effects, and out-of-order/torn I/O—uncovering a permanent corruption bug in etcd's `bbolt` storage engine.

4. Key Points
- **Why container kills miss durability bugs**: Sending `SIGKILL` to a container leaves the host kernel and its page cache intact, so background kernel writeback still flushes unsynced writes to disk; real power failure destroys all un-`fsync`ed page-cache data.
- **Why FUSE beats eBPF and custom block devices**: eBPF can inject syscall errors but cannot buffer data and selectively drop it later, while block-device fault injectors sit below the filesystem and cannot distinguish `fsync` flushes from background kernel writeback—missing un-`fsync`ed data bugs.
- **From LazyFS to Rust-based Amnesia**: After extending INESC TEC/Jepsen's FUSE-based LazyFS, Antithesis wrote Amnesia in Rust, switching from path-based tracking to inode-based tracking (simplifying renames, hard links, and open unlinked files) and holding both volatile and "durable" state in memory so `fsync` is a fast bookkeeping update with zero real disk I/O.
- **Simulating `fsyncgate` (`EIO`) page-cache semantics**: On Linux filesystems like `ext4`, the kernel clears a page's dirty bit *before* submitting it to the driver; if the write fails with `EIO`, the page remains marked clean, causing a subsequent `fsync` retry to report success without persisting the data—a behavior Amnesia reproduces in its internal cache.
- **Exposing storage concurrency races**: Amnesia parks syscalls (bounded by a backstop deadline) so the fuzzer can complete operations out of order, and splits writes/reads into chunks to produce legal partial interleavings (torn reads/writes across concurrent threads).
- **Correlated fault injection**: Rather than cutting power at arbitrary timestamps, Amnesia injects power failures at three points per disk syscall—before applying, partly applied, and fully applied before return—collapsing redundant timing states so the fuzzer spends budget exploring failure-induced state transitions.
- **Real-world `bbolt` (`etcd`) corruption bug**: Combining an `EIO` failure on `bbolt`'s meta-page `fsync` with a subsequent power failure revealed that `bbolt` could exit, restart against a still-warm page cache, mistake the unpersisted meta page for a committed transaction, overwrite live pages, and then panic permanently on every open once the cached meta page was evicted.

5. Deep Dive (Structured Understanding)
**Problem**
Distributed databases and storage engines rely on careful sequences of writes, renames, write-ahead logs, and `fsync` calls to survive crashes. Conventional tests—including random container `SIGKILL`s—fail to exercise real storage failure semantics: lost page-cache buffers, `fsync` `EIO` dirty-bit clearing (`fsyncgate`), torn concurrent reads/writes, and rare compound sequences where an I/O error precedes a power loss.

**Approach**
Antithesis built Amnesia, a FUSE-layer fault-injecting filesystem integrated directly with its deterministic simulation fuzzer:
1. Emulates the kernel page cache in user space (in Rust, keyed by inode and stored entirely in memory for speed) while disabling kernel-cache masking via LazyFS-proven FUSE patterns.
2. Models both syscall return errors (`EIO` with dirty-flag clearing) and concurrency hazards (fuzzer-controlled syscall completion ordering and chunked partial reads/writes).
3. Ties power-loss triggers directly to syscall boundaries (`nothing applied`, `partly applied`, `fully applied`) so swarm testing and fuzzing explore high-value crash windows deterministically.

**Key Insight**
Effective storage fault injection requires intercepting at the *syscall/inode boundary* (FUSE) rather than the block layer, and correlating faults *with disk operations* rather than wall-clock time—because the hardest bugs (like `bbolt`'s `EIO`-then-power-loss corruption) only emerge from exact interactions between page-cache state, error handling, and crash timing.

**Result / Impact**
The injector uncovered production-critical data-loss bugs across customer systems and an open-source permanent-corruption bug in `bbolt` (etcd's storage backend) that could not be triggered by process kills or single-fault tests alone.

6. Why It Matters
- **Distributed Systems & Databases**: Provides a concrete mental model and testing blueprint for storage durability hazards (`fsyncgate`, torn writes, page-cache aliasing after `EIO`) that invalidate naive crash-recovery assumptions.
- **Reliability / Observability & Infrastructure**: Demonstrates why process-kill chaos testing (`SIGKILL` / pod eviction) gives false confidence about power-loss durability unless page-cache and writeback semantics are explicitly broken or emulated.
- **Platform Engineering**: Shows how FUSE + fuzzing ("correlated faults") can turn rare, multi-step storage failure modes into reproducible, automated regression checks.

7. Critical Analysis
- **FUSE vs. real filesystem diversity**: Although the authors note customers run `ext4`, `XFS`, and `ZFS`—each with distinct failure behaviors—Amnesia is a single in-memory FUSE model approximating Linux page-cache semantics. It does not execute real `ext4`/`XFS`/`ZFS` journaling or on-disk allocator code, so filesystem-specific metadata ordering quirks outside Amnesia's model remain untested.
- **No performance or scale benchmarks**: The post notes Amnesia is "much faster" than LazyFS because it avoids backing-disk I/O, but provides no throughput/latency overhead figures or memory limits for simulating large multi-gigabyte datasets entirely in RAM.
- **Proprietary fuzzer coupling**: While LazyFS is open source, Amnesia and the correlated fuzzer integration are part of Antithesis's commercial platform, limiting direct standalone reuse outside Antithesis.

8. Connections
- **LazyFS (INESC TEC & Jepsen)**: Amnesia directly builds on LazyFS's insight that FUSE can model volatile page caches in user space to catch missing `fsync`s, extending it from single-fault power-loss emulation to inode tracking, `EIO` dirty-bit clearing, and fuzzer-driven latency/torn-I/O interleavings.
- **PostgreSQL `fsyncgate` (2018)**: Reproduces the exact Linux page-cache mechanism reported by Craig Ringer in PostgreSQL—where `ext4` clears dirty bits before I/O submission so a retried `fsync` falsely succeeds—and shows its blast radius extending to `bbolt`/`etcd` when paired with a restart and later cache eviction.
- **FoundationDB & TigerBeetle Deterministic Simulation Testing (DST)**: Extends the DST philosophy (replacing wall-clock randomness with fuzzer-steered deterministic fault schedules) from network/process faults down into POSIX file-I/O and page-cache semantics.

9. Keywords
Fault Injection, FUSE, Deterministic Simulation Testing, fsyncgate, Power Loss Emulation, Torn Writes, bbolt, etcd, Page Cache, Storage Reliability

10. TL;DR
Because container `SIGKILL`s leave the kernel page cache intact, they miss real power-loss, `fsyncgate` (`EIO` dirty-bit clearing), and torn-I/O durability bugs.
Antithesis built Amnesia, an in-memory Rust FUSE filesystem keyed by inode and steered by its fuzzer to inject `EIO` cache side effects, out-of-order/partial syscalls, and power failures correlated to exact syscall phases.
Testing `etcd`'s `bbolt` engine with `EIO` followed by power loss exposed a permanent corruption bug where `bbolt` trusted an unpersisted meta page still lingering in the page cache.
