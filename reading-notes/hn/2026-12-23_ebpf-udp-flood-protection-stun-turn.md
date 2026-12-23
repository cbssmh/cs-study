1. Title
How we built UDP flood protection for Cloudflare Realtime

2. Source
Author / Organization: Tristan-Mihai Radulescu (Cloudflare)
Link: https://blog.cloudflare.com/dos-protection-stun-turn/
Date: December 22, 2026

3. One-line Summary
After a 2025 UDP burst tripped a shared egress rate limit and throttled legitimate WebRTC calls, Cloudflare deployed protocol-aware eBPF socket filters—backed by userspace-synced eBPF maps for TURN allocations—to drop invalid and high-rate STUN/TURN packets without adding XDP overhead to unrelated edge traffic.

4. Key Points
- **Why STUN/TURN are exposed to UDP floods**: `stun.cloudflare.com` (public, unauthenticated) and `turn.cloudflare.com` (authenticated relay) listen on UDP port `3478` (and port `443` to bypass restrictive firewalls). Internet scanners and attackers constantly send malformed UDP fuzzing and flood packets to those ports.
- **2025 shared-limit outage**: Cloudflare's edge `DoSD` daemon protects UDP services from amplification attacks (STUN has a `1.5x` amplification ratio: binding responses are 50% larger than requests) using a generic egress packets-per-second cap. Because that budget was shared across all sources, a single burst exhausted it and dropped packets for *all* legitimate Realtime users.
- **Why XDP was the wrong hook**: Although XDP is the fastest eBPF hook at the NIC layer, Cloudflare routes packets through anycast -> Unimog -> Linux routing -> `tubular` sockets. Running a STUN/TURN filter in XDP (before routing) would execute on every packet entering the edge server, adding nanosecond latency to unrelated services globally.
- **Socket-filter eBPF hook**: Attaching the filter at the Linux socket-filter eBPF hook executes *after* Linux routes a packet to the STUN/TURN socket and *just before* userspace—isolating filtering cost exclusively to Realtime traffic.
- **Stateless STUN vs. stateful TURN validation**: STUN validation checks packet structure against `RFC 8489` statelessly. TURN is stateful because clients lease temporary relay ports ("allocations"), so the userspace TURN server replicates allocation create, update, and delete events into an **eBPF map** that the socket filter checks before letting media packets enter userspace.
- **Per-user limiting + protocol filtering**: Alongside structural and allocation checks, Cloudflare added per-end-user rate limiting so abusive sources cannot exhaust shared egress capacity and cause noisy-neighbor drops.
- **Production test (Nov 18–21, 2026)**: During a 72-hour burst of hundreds of thousands of invalid packets against `stun.cloudflare.com` (baseline ~20,000 invalid packets/sec), Grafana UDP DoS dashboards showed far less egress pressure than during the 2025 incident.

5. Deep Dive (Structured Understanding)
Problem
Low-latency WebRTC services (STUN/TURN) run primarily over UDP on well-known and firewall-friendly ports (`3478` and `443`). When generic, shared egress rate limits guard against amplification attacks, a single flood or scanner spike starves legitimate real-time calls—yet moving naive filtering too early in the network stack (XDP) penalizes every unrelated service sharing the edge host.

Approach
1. **Separate legitimate protocol traffic from noise**: Drop malformed UDP packets that do not conform to `RFC 8489` (STUN) or lack an active relay allocation (TURN), preventing invalid traffic from reaching userspace or inflating egress pressure.
2. **Place the filter at the socket boundary**: Choose a Linux eBPF socket filter rather than XDP so packet inspection runs only after Linux routing delivers packets to the `tubular`/STUN/TURN sockets, protecting shared edge hosts from global hot-path latency regressions.
3. **Bridge userspace state into kernel fast paths**: Mirror TURN allocation lifecycles (create, update, delete) from userspace into an eBPF map so the kernel filter can drop stray packets targeting nonexistent allocations without a userspace context switch, paired with per-user rate limiting.

Key Insight
The "fastest" kernel hook is not always the right architectural boundary: on multi-tenant edge servers, placing protocol-specific filtering *after* demultiplexing (socket-filter eBPF) instead of *before* routing (XDP) trades minimal extra per-packet traversal for zero collateral latency across unrelated workloads, while eBPF maps make stateful protocol checks practical inside the kernel.

Result / Impact
Cloudflare eliminated the shared-budget blast radius exposed by the 2025 incident and validated the eBPF socket filter under live invalid-packet floods on `stun.cloudflare.com` in November 2026, keeping Realtime egress pressure low without degrading its ~4.2 ms average peer-to-peer TTFB (`iceperf.com`).

6. Why It Matters
- **Infrastructure & Networking**: Demonstrates a concrete, production-tested rule for choosing between XDP and socket-level eBPF hooks on shared multi-service hosts—and how to handle stateful protocols (like TURN allocations) via eBPF maps.
- **Reliability & DoS Protection**: Highlights a classic self-inflicted outage pattern: coarse, shared protective rate limits convert a localized traffic burst into a fleet-wide outage for legitimate users ("noisy neighbor" amplification inside the defense layer itself).
- **Security / Platform Engineering**: Shows how protocol-aware input filtering plus per-source budgets outperform raising global limits (which only postpones amplification and exhaustion risks).

7. Critical Analysis
- **Missing implementation and performance specifics**: The post omits exact eBPF map types/sizing (e.g., LRU hash vs. standard hash), garbage-collection behavior if the userspace TURN daemon crashes, memory/CPU overhead per core, and whether per-end-user rate limiting lives in eBPF or userspace.
- **Screenshot-only metrics and slight wording ambiguity**: The article references Grafana charts showing reduced DoS detections compared to 2025 without printing exact peak PPS or drop ratios in text; it also writes "hundreds of thousands of invalid packets over a 72-hour period" right next to a baseline of "around 20,000 invalid packets per second," leaving ambiguous whether the spike was per second or cumulative.
- **Unaddressed NAT/CGNAT trade-off**: Per-end-user rate limiting on public STUN/TURN relies on identifying an "end user" (typically source IP/port), yet the post does not discuss how false positives are avoided for dense mobile or corporate NAT/CGNAT gateways sharing a single public IP.

8. Connections
- **Multi-Tenant Rate Limiting & Fair Queueing**: Mirrors the same noisy-neighbor lesson seen in Cloudflare's shared-vs-global rate-limiting designs—replacing a single global bucket with per-source/per-actor isolation stops one attacker or misbehaving client from starving everyone else.
- **Kernel-Userspace State Sync via eBPF Maps**: Follows the established Linux dataplane pattern used in Cilium, Katran, and Cloudflare's Unimog/DNS filters: keep control-plane logic and auth in userspace, sync minimal lookup state into eBPF maps, and enforce cheap allow/drop checks in the kernel.
- **Defense Placement Trade-Offs (NIC/XDP vs. TC vs. Socket Filter)**: Reinforces that packet-filter placement should match traffic scope—global L3/L4 drops belong in XDP, whereas protocol-specific, stateful checks for one multi-tenant daemon belong at `SO_ATTACH_BPF` / socket filters to keep blast radius contained.

9. Keywords
eBPF, Socket Filter, XDP, UDP Flood, DDoS Protection, STUN, TURN, WebRTC, Cloudflare Realtime, eBPF Maps

10. TL;DR
In 2025, a UDP burst hit Cloudflare's shared `DoSD` egress limit (designed to prevent `1.5x` STUN amplification attacks), dropping packets for legitimate WebRTC TURN users across the service.
Cloudflare replaced coarse protection with per-user limiting and protocol-aware **eBPF socket filters**—deliberately avoiding XDP so filtering runs only *after* Linux routes packets to STUN/TURN sockets—validating stateless STUN packets (`RFC 8489`) and stateful TURN allocations via userspace-synced eBPF maps.
Live invalid-packet spikes on `stun.cloudflare.com` (Nov 18–21, 2026) confirmed lower egress pressure, though the post omits exact eBPF map/CPU specs and CGNAT false-positive trade-offs.
