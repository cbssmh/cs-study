1. Title
The Anthropic and OpenAI SDKs blew up my Go binary size by 75 MB

2. Source
Author / Organization: Joseph Liu (Joe's Blog)
Link: https://jo3-l.dev/posts/chonky-sdk/
Date: December 15, 2026
HN discussion: https://news.ycombinator.com/item?id=50906767

3. One-line Summary
Importing Go's `html/template` (which disables global method dead-code elimination via `reflect.Value.MethodByName`) combined with package-level `func init()` union registrations caused the Anthropic and OpenAI Go SDKs to bloat a small Go binary by 75 MB.

4. Key Points
- **Observed bloat**: In a small Go project making basic LLM API calls, the compiled binary exceeded 100 MB, with 75 MB attributable to the Anthropic (25 MB) and OpenAI (51 MB) Go SDKs; the Anthropic SDK also required 2 GB to build.
- **How `reflect` disables Go DCE globally**: When `reflect.Value.MethodByName` is called anywhere in a binary with a non-constant method name, the Go linker conservatively disables dead-code elimination (DCE) for all exported methods across the entire program.
- **Indirect trigger via `html/template`**: Although the project never imported `reflect` directly, using Go's standard `html/template` triggered this conservative linker fallback; because `openai.Client` and `anthropic.Client` expose nested service structs, ~500 unused service methods were linked into the binary.
- **Residual bloat after removing reflection**: Temporarily removing `html/template` shrank the Anthropic and OpenAI SDK footprints substantially (reported as dropping from 25 MB to 8–12 MB and from 51 MB to 25–29 MB), leaving tens of megabytes still unexplained by reflection alone.
- **Root cause in generated `init()` functions**: Both generated SDKs model discriminated union request/response types (such as `AudioVoiceNewParams`) by registering type variants inside package `func init()` via `apijson.RegisterUnion[...]`. Because `init()` runs unconditionally at startup, every union type and variant stays reachable at runtime even if unused.
- **Practical workaround**: Replacing both SDKs with direct HTTP calls eliminated the binary bloat and restored fast builds for simple request/response usage.

5. Deep Dive (Structured Understanding)
Problem
A developer using Go to make basic LLM API calls expects unused endpoints in large generated SDKs to be stripped by the compiler and linker. Instead, the binary swelled past 100 MB, with 75 MB coming from unused Anthropic and OpenAI SDK surface area.

Approach
1. **Isolate the reflection-induced DCE failure**: Trace why unused client methods survived linking and identify `html/template` as the indirect caller of `reflect.Value.MethodByName`, then measure binary size with `html/template` removed.
2. **Inspect the remaining SDK footprint**: Examine the generated SDK source (`AudioVoiceNewParams` and `apijson.RegisterUnion`) to find why tens of megabytes still persisted without `reflect`, identifying unconditional `func init()` registration of discriminated-union variants.
3. **Eliminate the dependency**: Drop both SDKs in favor of direct HTTP requests for basic API calls.

Key Insight
Binary size in Go is governed by a whole-program reachability interaction: any single indirect `reflect.Value.MethodByName` call in an unrelated package (like `html/template`) turns every exported method reachable from a live client struct into unprunable code, while generated `func init()` type registries defeat DCE even when reflection is absent.

Result / Impact
The post prompted an immediate engineering response from OpenAI on Hacker News—shipping a 20% binary-size reduction in `openai-go` plus a follow-up ~10% PR and considering a minimal Responses-only package—while reinforcing why Go teams with simple LLM needs often bypass monolithic generated SDKs.

6. Why It Matters
- **Backend Engineering**: Demonstrates a subtle, production-relevant Go linker behavior (`MethodByName` disabling global exported-method pruning) that turns routine standard-library choices (`html/template`) into multi-megabyte binary regressions when paired with broad client structs.
- **Platform Engineering & DevOps**: Highlights how monolithic OpenAPI-generated SDKs inflate CI build memory (2 GB reported for the Anthropic SDK), compile times, and container/CLI distribution sizes—and why splitting packages or avoiding `init()`-time global registries is essential for Go library authors.
- **AI Engineering**: Captures a growing architectural trade-off in LLM integrations: full generated SDKs simplify complex streaming, multipart, and tool-call edge cases, whereas thin custom HTTP clients keep binaries tiny and decoupled from fast-changing provider schemas.

7. Critical Analysis
- **Minor arithmetic inconsistency in the post**: When reporting binary sizes after removing `html/template`, the author writes "8 MB (down from 25) and ... 25 (down from 51)" in one sentence and "12 MB and 29 MB" in the very next sentence without clarifying whether the second pair reflects a different build flag or measurement.
- **Single-project scope**: The measurements come from one small project using basic non-streaming calls; the author acknowledges that full SDKs provide more value for streaming, complex parameters, and edge-case handling, and does not benchmark compile-time or memory impact of alternative Go HTTP wrappers.
- **Blame framing on `init()` vs. OpenAPI generators**: While the author notes Opus 5.5 suggested a fix for the `init()` union registration, the post does not show the proposed alternative (such as lazy per-type registration or code-generated `UnmarshalJSON` methods) or verify whether it preserves `apijson` semantics.
- **HN community perspective**:
  - An OpenAI API engineer (`justinblat`) acknowledged the issue, reported landing a 20% binary-size cut (`openai-go` commit `bcf09451608efc003...`) and another ~10% reduction (`pull/1411`), and noted OpenAI is considering a small Responses API-only package while defending full SDKs for SSE stream errors, multipart MIME, parallel tool-call assembly, and WebSocket interruptions.
  - Another Go developer (`julesrms`) pointed out additional non-obvious DCE killers in Go ecosystems: `gRPC`'s `x/net/trace` (pulled in by Google's `genai` SDK) and `go-cmp` comparers calling `reflect.Type.Method` in non-`_test.go` replay files; removing those cut their desktop app binary from >120 MB to 80 MB.
  - Several practitioners argued for skipping monolithic LLM SDKs entirely—reporting that custom Go HTTP clients covering multiple providers (including streaming) took ~4,300 lines and added only ~0.2 MB, or recommending OpenAPI-driven custom clients.

8. Connections
- **Go Linker Reachability & `reflect` (`MethodByName` / `Type.Method`)**: Connects directly to Go's well-known linker conservative-pruning rule, where any dynamic method lookup (`html/template`, `go-cmp`, `gRPC` reflection/trace) forces the linker to retain all exported methods on reachable types, turning large monolithic client structs into size multipliers.
- **Code Generation Anti-Patterns (`init()` Side Effects)**: Parallels similar binary-bloat issues in protobuf/gRPC and AWS/Kubernetes Go SDKs, where global `init()` registries or monolithic `Client` interfaces prevent modular tree-shaking unless packages and Go modules are sliced by endpoint or service.
- **Thin HTTP Clients vs. Monolithic SDKs in AI Tooling**: Reflects a broader shift in LLM application engineering where developers (often aided by coding agents) generate minimal, typed HTTP/SSE clients against provider OpenAPI specs rather than absorbing multi-megabyte generated SDKs.

9. Keywords
Go (Golang), Dead-Code Elimination (DCE), Binary Size, `reflect.Value.MethodByName`, `html/template`, `func init()`, OpenAI Go SDK, Anthropic Go SDK, Code Generation, Backend Engineering

10. TL;DR
A small Go binary exceeded 100 MB (75 MB from the Anthropic and OpenAI SDKs) because `html/template` called `reflect.Value.MethodByName`, forcing the Go linker to disable exported-method dead-code elimination globally and keep ~500 unused SDK methods.
Even without `html/template`, tens of megabytes remained because the generated SDKs register every discriminated-union type inside package `func init()` functions, keeping unused API types reachable at runtime.
Replacing the SDKs with direct HTTP calls eliminated the bloat, and the post prompted OpenAI engineers on Hacker News to ship immediate 20% + 10% binary-size cuts and consider a minimal endpoint-specific package.
