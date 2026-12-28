1. Title
A C++ compiler that is 40 times faster than GCC

2. Source
Author / Organization: Daniel Lemire (University of Quebec, TELUQ)
Link: https://lemire.me/blog/2026/12/26/a-c-compiler-that-is-40-times-faster-than-gcc/
Date: December 26, 2026

3. One-line Summary
Independent benchmarks of the new whole-program C/C++ compiler FTLC (`0.4.24`) against GCC `16.2` show `41x` faster single-core compile times and `2x`–`5x` lower compile memory with runtime code only `8%` slower on average, though compatibility gaps, silent miscompiles, and missing toolchain features keep it unsuitable for production shipping today.

4. Key Points
- **Unusual whole-program design**: In FTLC, `.o` object files store source code rather than machine code; actual code generation happens at link time with whole-program visibility, defaulting to `-O3` and emitting a static executable.
- **41x faster single-core compilation**: Tested on an Intel Xeon Gold 6548N (Emerald Rapids, Linux) with `-O3 -march=native` and FTLC's cache disabled, compiling 13 C/C++ libraries plus benchmarks took `4.1 s` in FTLC versus `169 s` in GCC `16.2`—ranging from `15x` (`fastbase64`, `xor_singleheader`) to `72x` (`CRoaring`: `18.0 s` vs `0.25 s`).
- **Even beats unoptimized GCC**: GCC `-O0` still took `78 s` total, making fully optimized FTLC `19x` faster than unoptimized GCC. With all cores enabled, GCC took `75 s` (bottlenecked by single-file compilation) versus `2.4 s` in FTLC.
- **Self-hosting benchmark (~225,000 lines in one translation unit)**: Compiling FTLC itself took `483 s` and `6.9 GB` RAM with GCC `16` `-O3`, versus `11.7 s` and `1.4 GB` on one core—or `2.3 s` and `2.9 GB` across all cores—in FTLC.
- **Competitive average runtime, sharp outliers**: Over the 13 libraries (geometric mean), FTLC-built binaries ran `8%` slower than GCC `16`, with most within `6%`. Notable regressions included `fast_float` (`1190 MB/s` vs `1630 MB/s`, executing `55%` more instructions) and `CRoaring` intersection size (`33 ms` vs `1.6 ms`, ~`20x` slower), while some benchmarks ran faster (`ada` `url_aggregator`: `61 ns/url` vs `68 ns/url`; `CRoaring` `census1881` unions: `242 µs` vs `393 µs`).
- **One SSE/AVX bug explained the worst regression**: Using legacy 128-bit SSE encodings while the upper half of wide registers was live caused Intel CPU stalls in `CRoaring`. Patching that encoding bug moved `CRoaring` overall from `20%` slower than GCC to `4%` faster.
- **Real compatibility and correctness gaps**: Only five libraries (`EWAHBoolArray`, `fast_double_parser`, `fastmod`, `streamvbyte`, `xor_singleheader`) built without changes; others required wrapper scripts or minor edits. Test pass rates were `fast_float` `19/19`, `ada` `386/462`, `simdutf` `93/96`, `simdjson` `156/180`, and `CRoaring` `15/27`—mostly from unbuilt test targets, plus one `simdjson` OOM-simulation test that compiled and returned the wrong answer and two invalid-code tests FTLC failed to reject.
- **Notable toolchain limitations**: FTLC cannot produce shared libraries, cannot link against prebuilt binary libraries, lacks AddressSanitizer, omits `_mm512_setr4_epi32`, silently yields nothing for `<linux/perf_event.h>`, mishandles C functions declared inside C++ namespaces, and errors on duplicate namespace function typedefs (breaking Google Benchmark).

5. Deep Dive (Structured Understanding)
Problem
Modern C++ compilation with GCC or Clang is slow and memory-hungry—especially on large single-translation-unit files where traditional per-file parallelism stalls—slowing developer feedback loops and self-hosted build pipelines. Yet fast alternative compilers historically sacrifice either optimization quality or C++ compatibility.

Approach
1. **Defer code generation to link time**: Store source inside `.o` files so FTLC performs whole-program `-O3` optimization once per build, parallelizing across cores even for a single 225k-line translation unit.
2. **Benchmark honestly across production libraries**: Compile 13 SIMD- and parser-heavy C/C++ libraries (`simdjson`, `simdutf`, `ada`, `CRoaring`, `fast_float`, etc.) on identical hardware with FTLC caching disabled, measuring single-core time, multi-core time, peak compile RAM, runtime throughput, and existing test suites.
3. **Diagnose outliers at the microarchitectural level**: Isolate the `20x` `CRoaring` slowdown to an SSE-vs-AVX transition stall, verify the fix directly in FTLC's own codebase (which rebuilds in seconds), and catalog minimal reproducers for frontend/header bugs.

Key Insight
Compiler engineering exhibits an extreme Pareto frontier: giving up decades of niche optimization passes and legacy toolchain features can buy a ~`40x` compile-time speedup and ~`5x` lower RAM with only an ~`8%` geometric-mean runtime penalty—*provided* basic codegen correctness rules (like avoiding AVX-to-SSE stalls) and language semantics are enforced.

Result / Impact
The benchmark establishes FTLC as a compelling proof point for ultra-fast, low-memory C/C++ compilation and rapid compiler self-iteration, while clearly drawing the line against production shipping until ABI/namespace bugs, silent header failures, shared/binary library linking, and sanitizer support mature.

6. Why It Matters
- **Backend Engineering & Developer Productivity**: Highlights how dramatically build-loop latency and peak RAM can drop (`8 min -> 2.3 s` on one huge TU) when compilers prioritize fast optimization pipelines over squeezing out the final few percent of runtime speed.
- **Infrastructure & CI/CD Economics**: Whole-program compilation that uses `1.4 GB`–`2.9 GB` instead of `6.9 GB` RAM opens the door to far denser CI build fleets and faster automated/agentic edit-compile-test loops—even if final release artifacts remain built by GCC/Clang.
- **Systems Reliability & Performance Engineering**: Demonstrates the classic pitfall of microarchitectural regressions (one legacy SSE encoding stalling Intel pipelines by `20x`) and why silent header failures (`<linux/perf_event.h>`) and miscompiles matter far more than average compile speed.

7. Critical Analysis
- **Narrow benchmark suite**: The 13 libraries are mostly compact, performance-tuned SIMD/parsing libraries authored by Lemire and collaborators—not sprawling enterprise C++ codebases with deep Boost/template metaprogramming, dynamic plugins, or third-party binary SDKs.
- **Static-only, no-external-binary model**: Not supporting shared libraries or linking binary-only dependencies automatically excludes a large fraction of real-world C/C++ applications, regardless of compile speed.
- **Correctness risk remains disqualifying for production**: Even on this relatively small suite, FTLC produced one silent wrong answer (`simdjson` OOM test), failed to reject two invalid programs, and silently yielded an empty `<linux/perf_event.h>`—all behaviors that can mask real bugs in dev builds.
- **No direct Clang/LLVM or mold/thinLTO comparison**: The test compares FTLC only against GCC `16.2` (`-O3` and `-O0`), leaving open how much of the single-core/multi-core gap narrows against Clang, Unity builds, or precompiled headers.
- **Minor counting quirk in the post**: The text references `13` libraries in the compile-time table and geometric-mean summary, while also listing `fast_double_parser` among the five libraries that built unmodified.

8. Connections
- **Go Toolchain Philosophy**: Mirrors the comment noted in compiler discussions around Go—deliberately accepting "good enough" (~`92%` of peak GCC speed) code generation in exchange for radically faster compilation and lower memory overhead.
- **AVX-to-SSE Transition Penalties on x86-64**: Lemire's `CRoaring` fix is a textbook example of Intel's well-known microarchitectural stall when legacy 128-bit SSE instructions execute with dirty upper 256/512-bit YMM/ZMM register state—turning a tiny codegen omission into a `20x` runtime cliff.
- **Dual-Compiler Workflows (Fast Dev vs. Optimizing Release)**: Parallels existing C++/Rust practices where engineers use fast linkers/profiles (`-O0`/`-O1`, `mold`, `lld`, Cranelift) during tight edit-test loops—or AI coding-agent iteration—while reserving heavy optimizing compilers (GCC/LLVM `-O3`/LTO) for final production builds.

9. Keywords
FTLC, C++ Compiler, GCC 16, Compile Time, Link-Time Code Generation, AVX/SSE Transition Penalty, Benchmarking, Whole-Program Optimization, Developer Productivity, Static Linking

10. TL;DR
Daniel Lemire benchmarked the new whole-program C/C++ compiler FTLC (`0.4.24`, source stored in `.o` files with link-time `-O3`) against GCC `16.2` across 13 libraries, finding `41x` faster single-core compiles (`169 s -> 4.1 s`), `19x` faster than GCC `-O0`, and a self-hosting build dropping from `483 s / 6.9 GB` to `2.3 s / 2.9 GB` on all cores.
Generated code averaged `8%` slower than GCC `16` (geometric mean), with a `20x` `CRoaring` regression traced to an SSE-vs-AVX encoding stall whose patch swung `CRoaring` overall to `4%` faster than GCC.
It is not ready for production shipping—only five libraries built unmodified, one `simdjson` test miscompiled, `<linux/perf_event.h>` silently emptied, and shared libraries, binary linking, and AddressSanitizer are missing—but it vividly illustrates the speed/optimality frontier of compiler design.