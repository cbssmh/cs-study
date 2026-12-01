1. Title
Uncovering Hidden TCP Throttling in the Linux Kernel

2. Source
Author / Organization: Daniel Sedlak / CDN77
Link: https://www.cdn77.com/blog/debugging-nginx-linux-contribution
Date: November 25, 2026
HN discussion: https://news.ycombinator.com/item?id=50699391

3. One-line Summary
CDN77 traced mysterious, self-healing `nginx` HTTP cache-miss slowdowns to an undocumented Linux `cgroup` memory-controller behavior where low page-reclaim efficiency over a hardcoded 2 MB scan window throttles every TCP socket in the cgroup without incrementing SNMP memory-pressure counters.

4. Key Points
- **Puzzling production symptoms**: Across multiple regions, CDN edge servers suffered multi-hour download-speed collapses (e.g., 3 a.m. to 8 a.m.) that recovered spontaneously, affected only `nginx` HTTP cache-miss connections while `curl` on the same host ran at full speed, and showed identical `sysctl`/`nginx` configs, normal CPU/RAM/disk metrics, and clean kernel logs.
- **Ruling out userspace via syscall tracing**: Hooking `read` and `epoll` syscall entry/exit points confirmed `nginx` was not stalling or under-reading—it issued `read()` calls immediately and drained sockets until `EAGAIN`.
- **Locating the TCP bottleneck with `bpftrace`**: Attaching a `kprobe` to `tcp_rcv_established` revealed `struct tcp_sock.rcv_ssthresh` clamped to `4 * advmss`, which `tcp_grow_window()` only sets via `tcp_adjust_rcv_ssthresh()` when `tcp_under_memory_pressure(sk)` returns true—even though `nstat` showed `TcpExtTCPMemoryPressures = 0`.
- **Hidden `cgroup` socket-pressure path**: Because `systemd` places each service in its own non-root `cgroup` with the `memory` controller loaded by default, `tcp_under_memory_pressure()` checks `mem_cgroup_under_socket_pressure(sk->sk_memcg)` even when no `memory.high` or `memory.max` limits are configured.
- **Reclaim-efficiency trigger ignores total free RAM**: Inside `vmpressure()`, once `vmpressure_win` (`SWAP_CLUSTER_MAX * 16` = 512 pages = 2 MB for 4 KB pages) is scanned, reclaiming less than ~40% of scanned pages sets `memcg->socket_pressure = jiffies + HZ` across the entire `cgroup`, shrinking receive windows for every socket in `nginx` for at least one second—even on cache-heavy servers with hundreds of gigabytes of free RAM.
- **Mitigation and upstream Linux 6.19 observability**: Moving `nginx` into the root `cgroup` eliminated the throttling (since `vmpressure()` returns early for `mem_cgroup_is_root(memcg)`) with zero OOM kills; CDN77 also upstreamed a `sock_throttled` counter to `/sys/fs/cgroup/**/memory.events` starting in Linux 6.19.

5. Deep Dive (Structured Understanding)
**Problem**
In high-throughput caching servers running `nginx` under `systemd`, transient multi-hour TCP throughput collapses occurred exclusively on cache-miss upstream fetches, leaving no errors in application logs, `dmesg`, or global TCP SNMP counters (`TcpExtTCPMemoryPressures`).

**Approach**
The engineer narrowed the fault boundary layer by layer:
1. Eliminated network/transit paths and configuration drift via cross-region comparisons and local `curl` tests on affected hosts.
2. Instrumented `read` and `epoll` syscalls to clear userspace `nginx` of slow reads.
3. Used `bpftrace` on `tcp_rcv_established` to catch `rcv_ssthresh` collapsing to `4 * advmss`, then traced `tcp_under_memory_pressure()` into `mem_cgroup_under_socket_pressure()` and `vmpressure()`.
4. Bypassed the non-root `cgroup` check immediately by moving `nginx` to the root `cgroup` and upstreamed `sock_throttled` telemetry into `memory.events` in Linux 6.19.

**Key Insight**
Linux's `vmpressure()` mechanism conflates *local reclaim efficiency* (freeing <40% of a tiny 2 MB scan window) with *system memory exhaustion*, and applies a blunt `cgroup`-wide socket-window clamp (`jiffies + HZ`) whenever the `memory` controller is merely loaded—creating silent, unlogged TCP throttling on cache-heavy workloads that never trigger global `tcp_memory_pressure`.

**Result / Impact**
Moving `nginx` to the root `cgroup` stopped the unexplained throughput collapses without memory instability, and Linux `6.19+` now exposes `sock_throttled` in `memory.events` so operators can directly observe `cgroup`-induced TCP throttling.

6. Why It Matters
- **Reliability / Observability & Infrastructure**: Closes a major blind spot in Linux production observability—showing why `nstat`/`TcpExtTCPMemoryPressures` cannot be trusted alone on `systemd`/containerized hosts, and giving operators a new `memory.events` metric (`sock_throttled`) in Linux 6.19.
- **Backend Engineering & Performance**: Essential context for any cache-heavy or high-bandwidth service (CDNs, reverse proxies, object stores, databases) running inside `systemd` units or container `cgroup`s, where page-cache churn can silently throttle network receive windows.
- **Linux Kernel & Open Source**: Demonstrates the complete engineering loop from production `bpftrace` root-causing to upstream kernel observability patches (`sock_throttled`), with a promised follow-up fix for the underlying throttling logic.

7. Critical Analysis
- **Root-cause fix still pending**: As the author notes in the postscript, adding `sock_throttled` in Linux 6.19 only makes the hidden throttling observable; the underlying 2 MB `vmpressure_win` / `memcg->socket_pressure` behavior itself remained unfixed in the kernel version described, and moving `nginx` to the root `cgroup` trades away per-service `cgroup` isolation.
- **Unquantified prevalence and missing `bpftrace` scripts**: The post gives a vivid single-incident example (3 a.m. to 8 a.m.) without quantifying how frequently throttling occurred across the fleet or sharing the exact `bpftrace` one-liners used, and omits the exact kernel version originally debugged.
- **HN community perspective**: Commenters (`majke`, `eikenberry`, `jeffbee`, `mk12`) highlighted `cgroup.memory=nosocket` as an alternative kernel boot workaround that avoids moving services to the root `cgroup`, noted that the hardcoded `vmpressure_win` `TODO` comment was recently updated in Linux mainline, and observed that `5.5%` of `.c` files in `7.4-rc5` still contain `TODO:` markers—pointing to broader fragility around Linux page-cache and dirty-ratio defaults.

8. Connections
- **Default `systemd` / Container `cgroup` Side Effects**: Mirrors how Kubernetes pods and `systemd` services inherit `cgroup v2` memory-controller accounting (`tmpfs`, page cache, and socket buffers charged to the unit's `memcg`), often causing surprising throttling or OOM behavior even when hosts show abundant free RAM.
- **`bpftrace` for "No-Error" Kernel Debugging**: Follows the classic Brendan Gregg eBPF observability workflow—using dynamic `kprobe`s on internal kernel functions (`tcp_rcv_established`) when userspace metrics and standard SNMP/procfs counters disagree.
- **Metric Blind Spots in Distributed Systems**: Parallels other observability gaps where aggregate host/global counters (`TcpExtTCPMemoryPressures`) mask per-tenant or per-`cgroup` state transitions until dedicated per-entity counters (`memory.events` `sock_throttled`) are added.

9. Keywords
Linux Kernel, TCP Throttling, cgroup Memory Controller, vmpressure, bpftrace, nginx, Receive Window (rcv_ssthresh), Memory Reclaim, Linux 6.19, Production Debugging

10. TL;DR
CDN77 traced multi-hour `nginx` cache-miss slowdowns to `tcp_under_memory_pressure()` clamping `rcv_ssthresh` to `4 * advmss` while global `TcpExtTCPMemoryPressures` remained `0`.
Even without `memory.high` or `memory.max` limits, `systemd`'s non-root `cgroup` memory controller triggers `vmpressure()` whenever fewer than ~40% of pages in a hardcoded 2 MB scan window are freed—throttling every socket in the `cgroup` for at least one second regardless of free host RAM.
Moving `nginx` to the root `cgroup` (or booting with `cgroup.memory=nosocket`) stopped the collapses, and CDN77 upstreamed a `sock_throttled` counter in `/sys/fs/cgroup/**/memory.events` for Linux 6.19.
