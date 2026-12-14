1. Title
Open-sourcing Infire: Lessons from building an inference engine in Rust

2. Source
Author / Organization: Sven Sauleau (Cloudflare)
Link: https://blog.cloudflare.com/open-sourcing-infire/
Date: December 11, 2026

3. One-line Summary
Cloudflare open-sourced its experimental Rust LLM inference engine `Infire`—which achieved up to ~44% faster prefill than SGLang 0.5.18 on 8x H200 GPUs using RDMA-disaggregated prefill/decode—while explaining why rapid model churn led it to standardize on community engines like vLLM and SGLang instead.

4. Key Points
- **Research goal and open-source release**: Built in Rust for fine-grained control over batching, memory, and CUDA kernels (requiring CUDA 13.0+), `Infire` is now released under Apache License 2.0 as a non-production reference implementation alongside a Python synchronous and polling API.
- **Architectural support for modern MoE/MLA models**: Supporting Kimi K2.5 and Kimi K2.7 Code required multi-expert routing per token and Multi-head Latent Attention (MLA), which caches a compact latent KV vector and positional key per token rather than full per-head KV vectors.
- **Benchmark gains on 8x H200s**: With AI agents tuning GPU kernels and interleaved pipeline-parallel prefill stages, `Infire` delivered up to ~44% faster prefill and ~14% faster decode than `SGLang 0.5.18` on Kimi K2.7 Code at higher concurrency, reducing time to first token.
- **Disaggregated prefill/decode (PD) over RDMA**: Because prefill is compute-bound and decode is memory-bandwidth-bound, `Infire` separates them into `infire-server-router`, a TP4/PP2 prefill server, and a TP8/PP1 decode server communicating over private RDMA links without CPU staging.
- **Zero-copy Mooncake KV transfer protocol**: The decode server tokenizes the prompt independently, pre-allocates GPU pages, and sends a `PUT /prefills/<request-id>/destination` payload containing token count, SHA-256 token digest, `fp8_e4m3` layout metadata, and RDMA page addresses; prefill verifies compatibility, transfers the KV cache via Rust bindings to Mooncake, and returns the first token `y₀`.
- **FP8 transfer sizing**: A BF16 KV cache for Kimi K2.7 Code reaches ~4.50 GB at 8k tokens and 144 GB at 256k tokens across 8 H200s (11.2 ms and 360 ms theoretical transfer times on eight 400 Gb/s InfiniBand links); `Infire` disaggregation supports FP8 only, halving both sizes and ideal transfer times.
- **Why Cloudflare chose not to ship Infire for new models**: Rapid architectural shifts—such as Kimi K3.1 Pro jumping from 1T to 2.8T parameters with new attention and data types—mean human review, testing, and operations still bottleneck custom engines, so Cloudflare prefers contributing to vLLM and SGLang.

5. Deep Dive (Structured Understanding)
Problem
Serving frontier LLMs at scale is constrained by GPU cost and utilization: co-locating compute-bound prefill and memory-bandwidth-bound decode on the same GPUs causes prefill bursts to stall token generation, while Python-based serving stacks can obscure low-level memory and kernel control.

Approach
1. **Build a clean-slate Rust + CUDA engine**: Implement model execution, batching, and KV-cache page management in Rust (with a Python `poll()` interface for token streaming) and use AI agents in an edit-benchmark loop to optimize kernels and interleave pipeline-parallel prefill stages.
2. **Disaggregate prefill and decode with strict handshake checks**: Split serving into a stateless HTTP router and separate RDMA-connected prefill (`TP4/PP2`) and decode (`TP8/PP1`) clusters, using token-digest and KV-layout verification before transferring `fp8_e4m3` KV pages directly between GPUs via Mooncake (with a 300-second cache retention timeout if no destination arrives).
3. **Evaluate total engineering ROI**: Measure benchmark wins against the ongoing maintenance cost of tracking fast-moving model architectures, attention variants, and new GPU generations.

Key Insight
Kernel and runtime optimizations in a custom Rust engine can yield substantial throughput gains (up to ~44% faster prefill than SGLang 0.5.18 on Kimi K2.7 Code), yet when model architectures evolve every few months and agent workloads hide per-token latency behind multi-step tool calls, human maintenance cost—not raw engine speed—becomes the decisive bottleneck.

Result / Impact
Cloudflare retired `Infire` from its new-model deployment path in favor of open-source ecosystems (vLLM, SGLang), while open-sourcing `Infire` and its Rust Mooncake bindings so the broader community can study and reuse its disaggregated RDMA design.

6. Why It Matters
- **AI Engineering / Infrastructure**: Provides a concrete, inspectable blueprint for disaggregated prefill/decode serving—including exact TP/PP asymmetry (`TP4/PP2` vs. `TP8/PP1`), FP8 KV-cache layout validation, and GPU-to-GPU RDMA transfer math.
- **Platform Engineering & Cloud / DevOps**: Illustrates a rare, candid build-vs-adopt inflection point: even with AI agents accelerating kernel tuning and model ports, human review and operational overhead favor shared open-source inference runtimes over proprietary engines.
- **Backend & Systems Engineering**: Shows how Rust can orchestrate CUDA execution, RDMA C++ bindings (Mooncake), and Python bindings (`poll()`-driven stepping) in latency-sensitive distributed serving.

7. Critical Analysis
- **Missing chart numbers and methodology details**: The blog post references prefill TPS, decode TPS, and TTFT charts comparing `Infire` and `SGLang 0.5.18`, but the exact concurrency curves, prompt/output length distributions, and whether SGLang was run in disaggregated mode for the 44%/14% headline comparison are not stated in the text.
- **Limited scope and security assumptions**: `Infire` disaggregation supports only FP8 KV caches, lacks application-layer authentication between router/prefill/decode nodes (requiring private network isolation), and is explicitly marked as non-production research code.
- **Unaddressed failure modes**: Aside from a 300-second prefill cache expiry timeout, the post does not detail how the router handles partial RDMA transfer failures, decode-node crashes mid-stream, or dynamic load balancing between prefill and decode pools.

8. Connections
- **Disaggregated Inference & Mooncake Architecture**: `Infire` adopts the same separation of compute-bound prefill and bandwidth-bound decode popularized by Mooncake, DistServe, and SGLang/vLLM PD disaggregation, using InfiniBand RDMA to bypass CPU memory copies.
- **Multi-head Latent Attention (MLA) KV Compression**: Supporting Kimi K2.5/K2.7's MLA (introduced prominently in DeepSeek-V2/V3) directly enables feasible 256k-context RDMA transfers by shrinking per-token KV state compared to standard multi-head/grouped-query attention.
- **Build vs. Buy in Fast-Moving Infrastructure**: Echoes broader platform-engineering lessons (such as custom compilers or internal orchestrators) where outperforming an open-source baseline on benchmarks does not justify the ongoing opportunity cost of chasing upstream ecosystem velocity.

9. Keywords
Infire, Rust, LLM Inference, Prefill-Decode Disaggregation, RDMA, Mooncake, Multi-head Latent Attention (MLA), KV Cache, SGLang, GPU Efficiency

10. TL;DR
Cloudflare open-sourced `Infire`, a Rust/CUDA research inference engine that outperformed SGLang 0.5.18 by up to ~44% on prefill and ~14% on decode for Kimi K2.7 Code on 8x H200 GPUs.
Its disaggregated architecture splits `TP4/PP2` prefill and `TP8/PP1` decode servers, validating prompt digests and FP8 KV-cache layouts before transferring pages GPU-to-GPU over RDMA via Mooncake.
Despite strong benchmark results, Cloudflare chose not to deploy `Infire` for new models because rapid model architecture churn makes human review and maintenance costlier than building on vLLM and SGLang.
