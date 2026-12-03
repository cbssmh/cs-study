1. Title
Post-quantum cryptography is still safe

2. Source
Author / Organization: JP Aumasson, Mari Galicer, Christopher Patton, and Bas Westerbaan / Cloudflare Blog
Link: https://blog.cloudflare.com/pq-is-still-safe/
Date: December 1, 2026

3. One-line Summary
Cloudflare's cryptography team evaluates Anthropic's November 30, 2026 lattice cryptanalysis papers and concludes that ML-KEM and ML-DSA remain practically secure because the proposed quantum attacks are "galactic algorithms" requiring billions of logical qubits and exponential runtimes orders of magnitude slower than classical attacks.

4. Key Points
- **What Anthropic published**: On November 30, 2026, Anthropic released four mathematics papers on lattice-based cryptography (alongside Lean formalizations), led by new theoretical quantum strategies for solving Module-LWE (learning with errors) and Module-SIS (short integer solutions).
- **Cryptosystem dependency split**: Standard post-quantum encryption (`ML-KEM`) relies solely on Module-LWE, whereas the `ML-DSA` signature standard relies on both Module-LWE and Module-SIS—meaning a practical solver for either problem would threaten `ML-DSA`.
- **Two reasons the new attack is not a practical threat**: First, a straightforward implementation would require billions of logical qubits (versus today's ~thousands of physical qubits, where a `10x`–`100x` scale-up threatens RSA and ECC far sooner). Second, the speedup is strictly asymptotic ("galactic"): for deployed `ML-DSA` parameters targeting `2^128` security, the attack's complexity scales exponentially (`2^x` with `x > 1,000`), making it orders of magnitude slower than the best known classical attacks.
- **Constructive lattice results in the same release**: Anthropic's companion papers tighten theoretical reductions between LWE/SIS and worst-case lattice problems, accelerate algorithms for other lattice problems that do not affect `ML-KEM`/`ML-DSA`, and advance foundations for fully homomorphic encryption (FHE), publicly deniable encryption, lattice-based attribute-based encryption, and indistinguishability obfuscation.
- **Cloudflare's deployment baseline**: Cloudflare began migrating in 2019, enabled post-quantum encryption across websites and APIs in 2022, and reports that `73%` of human traffic to Cloudflare is post-quantum encrypted as of December 1, 2026.
- **Role of AI in cryptanalysis**: Rather than breaking fundamentally hard problems, AI acts as a cross-domain knowledge aggregator that accelerates discovery of attack refinements and implementation-level optimizations—helping defenders validate security margins faster than adversaries.

5. Deep Dive (Structured Understanding)
**Problem**
The November 30, 2026 release of Anthropic's lattice-cryptanalysis papers triggered widespread speculation that deployed post-quantum cryptography (`ML-KEM`, `ML-DSA`)—alongside RSA and ECC—might be broken, leaving infrastructure operators uncertain whether emergency cryptographic changes were needed.

**Approach**
Cloudflare's cryptography engineers examined the concrete resource requirements and asymptotic scaling of Anthropic's quantum lattice solvers against NIST-standardized `ML-KEM` and `ML-DSA` parameter sets, separating theoretical asymptotic advances from practical cryptanalytic risk and contextualizing the companion foundational papers.

**Key Insight**
In cryptanalysis, an asymptotic or quantum-algorithmic breakthrough does not automatically translate into a security break: when constant factors and overhead push crossover thresholds into "galactic" regimes (billions of logical qubits and `> 2^1000` operations), real-world `128`-bit security margins remain intact, and AI-assisted research primarily serves to map exact security levels earlier.

**Result / Impact**
Organizations deploying `ML-KEM` and `ML-DSA` need not halt or revert post-quantum migrations; classical RSA/ECC remains far more exposed to near-term quantum scaling, while lattice standards retain comfortable margins even as AI accelerates cross-disciplinary mathematical discovery.

6. Why It Matters
- **Security / DevSecOps & IT Risk / Governance**: Provides an immediate, grounded risk-triage framework for security teams fielding executive or customer questions about post-quantum cryptography rumors—distinguishing asymptotic quantum papers from actionable vulnerabilities.
- **Infrastructure**: Reinforces continuing TLS/API post-quantum migration (`ML-KEM` key exchange) without panic-switching algorithms, given that classical RSA/ECC remains the closer quantum target.
- **AI Engineering / Secure AI & Software-Industry Changes**: Highlights a concrete shift in how frontier AI + formal verification (Lean) are entering theoretical mathematics and cryptanalysis, accelerating both offensive circuit optimizations and defensive cryptographic foundations.

7. Critical Analysis
- **Early, high-level triage rather than full peer-reviewed audit**: The authors explicitly note the papers "just dropped, and it will take some time for experts to properly unpack them," and their post cites only high-level complexity bounds (`x > 1,000`, billions of logical qubits) without linking directly to the individual papers or walking through the mathematical reductions.
- **Optimistic framing on AI-assisted cryptanalysis**: The assertion that "if a cryptosystem is fundamentally secure, no AI or quantum computer will ever break it" and that AI-driven cryptanalysis will not follow a "worse before it gets better" curve is philosophical rather than empirical—especially since standards' security margins *can* erode incrementally if future AI-assisted optimizations shrink today's galactic constant factors.
- **Operational guidance gap**: While reassuring readers that Cloudflare-protected infrastructure is safe, the post does not discuss crypto-agility practices (such as hybrid classical + PQ key exchange or automated certificate/algorithm rotation) that organizations should maintain in case future refinements narrow lattice margins.

8. Connections
- **Galactic Algorithms (Lipton & Regan) & Quantum Cryptanalysis**: Mirrors classic galactic-algorithm gaps (like Coppersmith-Winograd matrix multiplication or theoretical integer-factorization bounds) where an asymptotically superior algorithm loses to simpler methods at every physically realizable input size.
- **Hybrid Post-Quantum TLS Migrations (`X25519MLKEM768`)**: Reinforces the rationale behind IETF/Cloudflare hybrid key-exchange deployments—pairing classical ECDHE with `ML-KEM` so traffic remains protected even if *either* classical or lattice assumptions suffer an unexpected break.
- **AI + Formal Verification in Mathematics**: Connects directly to the growing use of Lean formalization alongside AI-assisted proof search (linking Anthropic's Lean-formalized math papers to broader questions about kernel soundness and multi-verifier trust in formal proofs).

9. Keywords
Post-Quantum Cryptography, ML-KEM, ML-DSA, Module-LWE, Module-SIS, Lattice Cryptography, Galactic Algorithm, AI-Assisted Cryptanalysis, Quantum Computing, Cloudflare

10. TL;DR
Anthropic's November 30, 2026 lattice-cryptanalysis papers introduce new theoretical quantum approaches for Module-LWE and Module-SIS, which underpin `ML-KEM` and `ML-DSA`.
Cloudflare's cryptography team explains that these attacks are impractical "galactic algorithms"—requiring billions of logical qubits and `> 2^1000` operations on `ML-DSA` (`2^128` target), orders of magnitude slower than known classical attacks.
Post-quantum TLS migrations remain sound (`73%` of Cloudflare human traffic is already PQ-encrypted), while AI-assisted math and Lean formalization are accelerating both cryptanalysis and advanced primitives like FHE.
