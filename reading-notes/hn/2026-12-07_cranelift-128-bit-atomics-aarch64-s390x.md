1. Title
Implementing 128-bit atomics in Cranelift

2. Source
Author / Organization: Aelin Reidel / Trifecta Tech Foundation
Link: https://trifectatech.org/blog/implementing-128-bit-atomics-in-cranelift/
Date: December 2, 2026

3. One-line Summary
Adding 128-bit atomic operations to Cranelift's AArch64 and s390x backends—using `ldaxp`/`stlxp` exclusive monitor loops, ISLE lowering rules, and `reg_early_def` register constraints—eliminated the last patches needed for `rustc_codegen_cranelift` to compile the Rust standard library.

4. Key Points
- **Unblocking `rustc_codegen_cranelift`**: While Cranelift's `x86_64` backend supported 128-bit atomics since late 2024, missing AArch64 (and s390x) support meant two out-of-tree patches were still required to compile Rust's `std`.
- **Sequential consistency on ARMv8.0**: Because Cranelift models atomics for WebAssembly (`wasmtime`), all atomic operations require sequentially consistent (`SeqCst`) ordering; ARMv8.0's `ldaxp`/`stlxp` only provide acquire/release semantics, and ARMv8.1 LSE / ARMv9.3 LSE128 extensions cannot be assumed in the baseline target.
- **Exclusive-monitor load loop**: Following LLVM's `-Ctarget-feature=-outline-atomics` output, even a 128-bit atomic *load* (`LoadAcquire128`) must emit an `ldaxp` + `stxp` + `cbnz` retry loop so the CPU's exclusive monitor enforces a single total modification order with concurrent writes.
- **ISLE lowering & machine encoding**: A higher-precedence rule (`rule 1`) in `lower.isle` lowers `atomic_load.i128` to a new `LoadAcquire128` instruction returning two 64-bit `ValueRegs` plus a `scratch` register, encoded directly from the ARM Architecture Reference Manual (`enc_ldaxp`, `enc_stxp`, and `LabelUse::Branch19` for `cbnz`) with `add_trap` metadata for memory traps.
- **Register-allocator `SIGSEGV` bug**: Testing nested calls under `gdb` with `PERF_BUILDID_DIR=1` (emitting `/tmp/perf-$PID.map`) revealed `ldaxp x0, x1, [x0]` clobbering the base address before `stxp`—because `reg_def` assumes writes happen after all reads, whereas multi-instruction pseudo-ops require `reg_early_def` on `rt1`, `rt2`, and `scratch` so `regalloc` never aliases them with `rn`.
- **Target-specific s390x ABI handling**: RISC-V `rustc` targets do not expose 128-bit atomics (`max_atomic_width < 128`), but `s390x` does—and because `s390x` passes 128-bit integers indirectly into vector registers, the backend keeps 128-bit values in vector registers for simplicity and speed.
- **Shipped upstream**: 128-bit atomic support for AArch64 and s390x landed in Cranelift `0.138`, allowing `rustc_codegen_cranelift` to compile the Rust standard library unpatched.

5. Deep Dive (Structured Understanding)
**Problem**
`rustc_codegen_cranelift` could compile most Rust crates as a fast alternative codegen backend to LLVM, but failed to compile the Rust standard library unpatched because Cranelift lacked 128-bit atomic operations on AArch64 and s390x.

**Approach**
The author traced LLVM's baseline ARMv8.0 codegen via Compiler Explorer, then wired 128-bit atomics through every layer of Cranelift's AArch64 backend (and subsequently s390x):
1. Added `filetests` (`atomic_load.clif`, `atomic-128.clif`) to drive lowering and QEMU-emulated JIT execution tests.
2. Defined `LoadAcquire128` and `load_acquire_128` in ISLE with precedence `1` so `$I128` routes to two 64-bit GPRs (`ValueRegs`) instead of `LoadAcquire`.
3. Taught `aarch64_get_operands` register liveness (fixing a `reg_def` vs. `reg_early_def` aliasing crash caught via `PERF_BUILDID_DIR=1` + `gdb`) and added `enc_ldaxp`/`enc_stxp` binary encoders and `Branch19` loop emission in `emit.rs`.

**Key Insight**
When a single logical VCode instruction expands into a multi-instruction loop (`ldaxp` -> `stxp` -> `cbnz`), the compiler's register allocator must be told via `reg_early_def` that output and scratch registers are written *before* the final instruction reads the input address register—otherwise `regalloc` legally reuses `rn` for `rt1`, causing an immediate `SIGSEGV` on retry or store.

**Result / Impact**
Cranelift `0.138` shipped full 128-bit atomic support on AArch64 and s390x, removing the last standard-library patches from `rustc_codegen_cranelift` and providing a clear contributor blueprint for Cranelift's ISLE, `regalloc`, and JIT-debugging workflow.

6. Why It Matters
- **Infrastructure & Systems Engineering**: Moves `rustc_codegen_cranelift` a major step closer to production readiness as a fast debug/dev codegen backend for full Rust toolchains—including standard library builds on ARM64 servers and Apple Silicon.
- **Compilers & Runtime Design**: Teaches concrete, transferable mechanics of lowering memory-ordered atomics onto weakly ordered architectures (ARMv8.0 LL/SC loops for `SeqCst`) and avoiding subtle register-allocation aliasing bugs in macro-expanded instructions.
- **WebAssembly Ecosystem**: Strengthens `wasmtime`/Cranelift's baseline `i128`/atomic codegen infrastructure across non-x86 architectures.

7. Critical Analysis
- **Baseline LL/SC fallback without LSE/LSE128 fast paths**: As the author notes, targeting ARMv8.0 baseline omits ARMv8.1 LSE and ARMv9.3 LSE128 (`LDCLRP`/`SWPP`/`CASP`) optimizations, and does not implement LLVM-style `-moutline-atomics` runtime CPU detection—leaving potential contention/throughput penalties on modern Neoverse/Graviton cores when `has_lse` isn't used.
- **Single-threaded runtest limitation**: The author explicitly points out that `atomic-128.clif` performs only single-access correctness checks under QEMU, which verifies value decoding/encoding but cannot empirically catch subtle multi-core memory-ordering or exclusive-monitor races.
- **Walkthrough scope**: The post walks in full detail only through `atomic_load.i128`, leaving store, CAS, RMW, and the vector-register `s390x` implementation summarized via links to upstream PRs rather than analyzed in the text.

8. Connections
- **LLVM `outline-atomics` & ARMv8.0 vs. LSE**: Contrasts Cranelift's inline `ldaxp`/`stlxp` loop with GCC/LLVM's default `-moutline-atomics` dispatch helpers, which dynamically select `CASP`/LSE instructions at runtime on newer ARM CPUs.
- **Cranelift `PERF_BUILDID_DIR` & JIT Observability**: Uses the standard Linux `perf` JIT map convention (`/tmp/perf-$PID.map`) to bridge JIT-compiled anonymous memory pages with `gdb` disassembly—the same mechanism used to profile V8, JVM, and Wasmtime workloads.
- **ISLE Term-Rewriting Compiler Backends**: Illustrates Wasmtime/Cranelift's declarative ISLE lowering design, where typed Rust wrappers (`Writable<Reg>` vs. `Reg`) and explicit rule precedences catch operand-direction mistakes at compile time.

9. Keywords
Cranelift, 128-bit Atomics, AArch64, ARMv8.0, ISLE, Register Allocation, reg_early_def, Sequential Consistency, rustc_codegen_cranelift, Wasmtime

10. TL;DR
To let `rustc_codegen_cranelift` compile the Rust standard library unpatched, Trifecta Tech implemented 128-bit atomics for Cranelift's AArch64 and s390x backends, shipping in Cranelift `0.138`.
On ARMv8.0 without LSE128, even a sequentially consistent 128-bit atomic load requires an `ldaxp`/`stxp`/`cbnz` exclusive-monitor loop emitted via ISLE rules and manual instruction encodings.
A subtle `SIGSEGV` during nested calls revealed that multi-instruction VCode ops must mark outputs and scratch registers with `reg_early_def`—not `reg_def`—so the register allocator never overwrites the base address mid-loop.
