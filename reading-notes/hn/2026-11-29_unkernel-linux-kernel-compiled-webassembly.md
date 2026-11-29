1. Title
unkernel: A real Linux kernel, compiled to WebAssembly

2. Source
Author / Organization: Pooya Parsa (pi0) and contributors / pithings (sponsored by Vercel)
Link: https://github.com/pithings/unkernel
Date: November 28, 2026
HN discussion: https://news.ycombinator.com/item?id=50674218

3. One-line Summary
`unkernel` compiles Linux 7.3.4 with a real Sv48 MMU directly into a single WebAssembly module while emulating only unmodified `aarch64` user space via a Zig-based interpreter and runtime Wasm JIT (`kwemu`), booting Alpine or Debian in under a second inside browsers and Node.js.

4. Key Points
- **Hybrid kernel-native / user-emulated split**: Unlike whole-machine emulators (`v86`, `QEMU` wasm) or syscall-reimplementing runtimes (`WebContainers`, `WASIX`), `unkernel` compiles Linux's real syscall, scheduler, memory-management, `ext4`, `overlayfs`, and TCP/IP subsystems to native WebAssembly while emulating only `aarch64` user-space binaries via `kwemu` (written in Zig and linked into the kernel).
- **Real MMU and JSPI task switching**: `arch/wasm` implements real Sv48 page tables walked by `kwemu`, enabling unmodified `fork`, `mmap`, copy-on-write, shared memory, threads, `cgroups`, `namespaces`, `userfaultfd`, and `systemd` (booting Ubuntu 26.10 to `multi-user.target`); task switching relies on WebAssembly JSPI (`WebAssembly.Suspending`) for real suspendable kernel stacks.
- **Native-speed syscalls, slower CPU-bound execution**: On Node (Nov 14–18, 2026 benchmarks), `/init` starts in ~`70 ms` and Alpine boots in ~`0.3 s` (`48 MiB` guest RAM, ~`10 MB` download); `getppid` takes ~`170 ns` (vs. `110 ns` native, `1.7 µs` `qemu-system`), `fork + exit + wait` takes ~`60 µs` (vs. `70 µs` native, `1.2 ms` `qemu-system`), while `kwemu`'s interpreter runs `250–300M` instructions/s and its runtime Wasm JIT speeds up shell/sort/gzip workloads `1.6x–2.3x` (OpenSSL AES-128-GCM ~`100 MB/s`, SHA-256 ~`160 MB/s`).
- **Two-tier `kwemu` execution**: Cold guest code runs through a decoded-op reference interpreter, while hot basic blocks—including ARMv8.0-A crypto extensions (`AES`, `PMULL`, `SHA`)—are compiled at runtime into Wasm modules whose output matches the interpreter bit-for-bit.
- **Paravirtual devices and host integration**: Small drivers (`kwblk`, `kwnet`, `kwfb`, `kwinput`, `kwsnd`, `kwvsock`, `kwshm`) expose IndexedDB/HTTP-range/local `ext4` disks, `9p`-over-`vsock` host mounts, zero-copy `/dev/shm`, ALSA audio, `evdev` input, and even guest OpenGL ES (`virglrenderer` -> WebGL2) and Vulkan 1.2 (`kwvk-naga.wasm` -> WebGPU).
- **Browser and CLI portability**: Runs via `npx unkernel` or a zero-dependency MIT-licensed TypeScript SDK across Node.js, Chrome/Edge `137+`, Firefox `153+`, and Safari `27+` (using a Wisp WebSocket proxy for browser TCP); SMP boots multiple CPUs across Web Workers on cross-origin isolated pages.
- **Explicit known limits**: Currently lacks IPv6, general ICMP/UDP (beyond DHCP/DNS), inbound network sockets, and `shutdown(SHUT_WR)` half-close over Wisp; DNS resolves to placeholder `198.18.0.0/15` addresses unless a custom lookup backend is supplied; FP/AdvSIMD and cold startup paths still fall back to the interpreter; and a Wasm trap in the kernel terminates the session.

5. Deep Dive (Structured Understanding)
**Problem**
Running real Linux environments in browsers or sandboxed JS runtimes has historically forced a three-way compromise: full-PC emulators (`v86`, `QEMU`) pay heavy emulation overhead on every syscall and page fault; syscall shims (`WebContainers`, `WASIX`) miss subtle Linux semantics (`cgroups`, `overlayfs`, `fork`); and NOMMU Linux-to-Wasm ports require recompiling every user-space binary and break `fork`/`mmap`.

**Approach**
`unkernel` splits the boundary right at the hardware/OS privilege line:
1. Compile Linux 7.3.4 (`arch/wasm`, building on `linux-wasm` and `wasm-ld` linker-script patches) directly to WebAssembly with real Sv48 page tables, so kernel paths execute at near-native Wasm speed and syscalls return directly from `kwemu` without an emulated trap layer.
2. Emulate only unmodified `aarch64` user-space binaries in `kwemu` (Zig), using a decoded-op interpreter plus a bit-identical second-tier Wasm JIT and Wasm JSPI for kernel thread suspension.
3. Bridge storage, networking, graphics, and IPC through lightweight paravirtual drivers (`kwblk`, `kwnet`, `kwvsock`, `kwshm`, `virtio_gpu`/WebGL2, `kwvk`/WebGPU) exposed via an MIT-licensed TypeScript SDK.

**Key Insight**
In interactive shells, package managers, CI scripts, and multi-process workloads, perceived sluggishness is dominated by kernel transitions—`fork`, `exec`, page faults, VFS lookups, and syscall round trips—rather than raw user-space ALU throughput. Compiling the *kernel* to Wasm while emulating only *user space* preserves 100% Linux ABI compatibility and near-native syscall latency without maintaining a custom POSIX reimplementation.

**Result / Impact**
Developers and applications can embed a full, persistent, unmodified Alpine or Debian `aarch64` Linux environment in ~`10 MB` with sub-second boot, `60 µs` `fork` latency, and direct TypeScript bindings for `exec`, `spawn`, `vsock`, `9p` mounts, and shared memory—requiring zero server compute.

6. Why It Matters
- **Infrastructure & Platform Engineering**: Opens a middle path between heavy server-side micro-VMs (Firecracker/Hyperlight) and incomplete browser JS containers—making zero-server-cost client-side Linux sandboxes, interactive docs, and local-first dev/test runners practical for unmodified Linux distributions.
- **Cloud / DevOps & Security / DevSecOps**: Demonstrates how WebAssembly's linear memory + JSPI + capability-explicit host interfaces (`net`, `mounts`, `vsock`) can isolate untrusted Linux workloads in browser tabs or Node workers with explicit, non-ambient host access.
- **Software-Industry Changes**: Shows the maturity of modern Wasm standards (`JSPI`, `Wasm SIMD`, `WebGPU`, `SharedArrayBuffer`) reaching the threshold needed to host an upstream Linux 7.x kernel with real MMU semantics.

7. Critical Analysis
- **Compute-bound and cold-start trade-offs**: While `fork` and `getppid` rival native speed, pure CPU work lags significantly (`apk add python3` takes `3.4 s`), cold startup code (like `npm` initialization) stays on the interpreter, and floating-point/AdvSIMD instructions still run interpreted even inside JIT-compiled blocks.
- **Dual-license boundary for commercial embedding**: Although the JS/TS SDK and web UI are MIT-licensed, the bundled Linux kernel (`7.3.4` + `arch/wasm`), `busybox`, and `virgl`/`kwvk` glue carry `GPL-2.0` (`MIT AND GPL-2.0-only` on the npm package), which organizations must account for when distributing embedded artifacts.
- **Browser compatibility and network caveats**: Requiring WebAssembly JSPI restricts browser support to very recent engines (Chrome/Edge `137+`, Firefox `153+`, Safari `27+`), SMP requires `Cross-Origin-Opener-Policy`/`Cross-Origin-Embedder-Policy` headers, and browser networking via Wisp drops TCP half-close (`SHUT_WR`) and general UDP.
- **HN community perspective**: Commenters (`jbverschoor`, `aktenlage`, `hbcdbff`) praised the sub-second boot, Wayland compositor speed, and explicit capability-based Wasm sandbox—highlighting education platforms and zero-infra browser dev environments (like `unlab.run`) as immediate wins—while skeptics questioned commercial viability beyond demos and noted that runtime Wasm JIT compilation relies on browser Wasm validation rather than static AOT code signing.

8. Connections
- **Kernarium, `linux-wasm`, and `minipg`/`h9`**: Directly extends the `arch/wasm` lineage (`linux-wasm`) and `Kernarium`'s native-kernel/emulated-userspace MMU concept, contrasting with `minipg`/`h9` (which runs native Linux binaries on host hypervisors via a Plan 9 kernel personality) and `v86`/`container2wasm` (full-machine emulation).
- **WebContainers & Browser Sandboxes**: Challenges proprietary JS-only POSIX shims like StackBlitz WebContainers by offering an open-source, real-Linux alternative that runs unmodified `apt`/`apk` binaries (Python, OpenSSL, Wayland apps) instead of Node-centric userlands.
- **Micro-VM Isolation (`Hyperlight` / `Firecracker`)**: While `Hyperlight` and `Firecracker` push Linux isolation down into lightweight server hypervisors, `unkernel` pushes a full Linux kernel *inside* the WebAssembly sandbox—trading native CPU throughput for universal browser/Node portability.

9. Keywords
unkernel, Linux Kernel, WebAssembly, Wasm JSPI, aarch64 Emulator, Software MMU, Paravirtualization, Wasm JIT, Browser Sandbox, Zig

10. TL;DR
`unkernel` compiles Linux 7.3.4 with real Sv48 page tables directly to WebAssembly and runs unmodified `aarch64` Alpine and Debian binaries on `kwemu`, a Zig-based interpreter and runtime Wasm JIT.
Because syscalls and `fork` run as native Wasm (`~170 ns` `getppid`, `~60 µs` `fork`) while JSPI handles kernel task switching, it boots in `0.3 s` in `48 MiB` RAM across browsers and Node.js without server infrastructure.
CPU-heavy and cold-start workloads remain well below native speed, Wisp browser networking omits TCP half-close and UDP, and the bundled kernel introduces `GPL-2.0` obligations alongside the MIT SDK.
