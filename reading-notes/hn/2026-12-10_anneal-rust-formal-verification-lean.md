1. Title
Anneal: Formal verification for Rust programs in Lean 4

2. Source
Author / Organization: Josh Liebow-Feeser, Mark Dittmer, and Jack Wrenn (Google)
Link: https://github.com/google/anneal
Date: Not stated
HN discussion: https://news.ycombinator.com/item?id=50818064

3. One-line Summary
Google's `Anneal` project verifies `unsafe` Rust code and developer-defined correctness specifications by lowering `rustc` MIR into Lean 4 while isolating proof-checking soundness inside a small, auditable Trusted Computing Base.

4. Key Points
- **Closing Rust's `unsafe` gap**: Safe Rust guarantees memory safety via the type system for all type-valid inputs, whereas `unsafe` functions (such as `usize::unchecked_div_exact`) admit type-safe inputs that still trigger undefined behavior.
- **Three-input verification workflow**: Via `cargo anneal verify`, developers supply a Rust program, a formal specification, and a Lean 4 proof; Anneal outputs a human-readable receipt detailing what is proven, assumed, or incorrect.
- **Proof-finding vs. proof-checking separation**: Untrusted tactics, proof libraries, and scripts generate proofs, while Lean 4's small typechecking kernel validates proof terms so buggy or adversarial proofs fail closed rather than smuggling false theorems.
- **Bounded Trusted Computing Base (`trusted/`)**: Soundness-critical logic is isolated into four components—compiler-to-MIR capture, boundary and specification auditing, orchestration and receipt integrity, and mechanized Rust MIR semantics.
- **External semantic grounding**: Anneal proves kernel-checked refinement and fault-equivalence theorems against a pinned `lean-miri` reference model (currently covering pointer-free scalar Profile v1) plus correspondence proofs against `MiniRust`, alongside differential testing and fuzzing against `rustc` (`-O0` and `-O2`) and Miri with Tree Borrows.
- **Sandboxing and multi-kernel replay**: Lean elaboration runs inside Linux OS sandboxes (`bwrap` or Landlock+seccomp) with default-deny pre-flight checks, and newer Lean toolchains (`v4.35.0+`) support out-of-process proof replay across independent kernels (`nanoda` and `con-ron`).
- **Alpha maturity and scope limits**: Anneal is explicitly alpha software ("a useful oracle for program bugginess," not yet a trustworthy correctness oracle); specifications currently live out-of-line in Lean modules, and experimental Profile v2 (slices, arrays, raw pointers) is not yet universally bridged to `lean-miri`.

5. Deep Dive (Structured Understanding)
Problem
Rust's type system enforces memory safety only within safe code; once a function crosses into `unsafe` Rust—or requires functional correctness invariants beyond memory safety—the compiler cannot express preconditions like `rhs != 0 && self % rhs == 0`. Relying solely on manual safety comments leaves human reviewers auditing every `unsafe` block and its informal invariants.

Approach
1. **Extract compiler semantics at MIR**: Anneal captures `rustc`'s Mid-level Intermediate Representation (MIR) along with exact compilation flags and target layout, lowering it to Lean 4 data types.
2. **Isolate the TCB under `trusted/`**: A Cargo workspace boundary (`anneal-audit`) prevents `trusted/` from depending on `tests/` or `tools/`, enforces syntactic pre-flight checks, and produces a TCB audit log and receipt bounding human review to specifications and explicit assumptions (such as FFI or inline assembly axioms).
3. **Validate the MIR model externally**: Rather than trusting its MIR semantics on faith, Anneal combines kernel-checked refinement proofs against `lean-miri` and `MiniRust` with differential testing against `rustc` and Miri, plus agent-driven mutation testing and red-teaming of capture and sandbox boundaries.

Key Insight
Treating proof search as untrusted and confining soundness to a small, sandboxed kernel-checked TCB—while continuously grounding the language semantics against independent references (`lean-miri`, `MiniRust`, `rustc`, Miri)—lets formal verification scale to complex proof generation (including agent-generated proofs) without trusting the proof generator.

Result / Impact
Anneal establishes an extensible open-source foundation (`Apache-2.0`, `MIT`, or `BSD-2-Clause`) for machine-checking `unsafe` Rust contracts and custom specifications, while explicitly bounding what remains outside the Rust Abstract Machine as auditable axioms.

6. Why It Matters
- **Security / DevSecOps**: Shifts `unsafe` Rust auditing from informal safety comments to machine-checked preconditions and an explicit TCB audit log, reducing undefined-behavior risk in systems and security-critical components.
- **AI Engineering / Secure AI**: As noted in both the project's continuous red-teaming harness and developer commentary, decoupling untrusted proof generation from a small trusted checker aligns directly with agent-assisted coding, where LLMs can shoulder proof toil without being trusted for soundness.
- **Backend & Infrastructure Engineering**: Targets the exact layer—low-level Rust libraries, runtimes, and performance-critical primitives—where teams drop into `unsafe` for speed or FFI interop.

7. Critical Analysis
- **Early alpha and narrow verified profile**: Universal `lean-miri` refinement proofs currently cover only Profile v1 (pointer-free scalars). The harder parts of real-world `unsafe` Rust—raw pointers, aliasing, borrowed slices, and arrays in Profile v2—remain experimental and not yet universally bridged.
- **Ergonomics gap**: Specifications currently live out-of-line in Lean modules rather than inline Rust annotations, and the README itself lacks a worked end-to-end Rust proof example (the maintainer noted examples are planned).
- **Remaining trust assumptions**: Verifying MIR does not verify LLVM or machine code generation; users must still trust that Anneal's MIR model agrees with `rustc`, that `rustc`'s backend (MIR to machine code) is bug-free, and that any axiomatized FFI/external crate assumptions hold.
- **HN community perspective**:
  - Maintainer `joshlf_` noted the repo surfaced publicly earlier than planned and emphasized that as AI agents make proof generation cheap, the core engineering bottleneck shifts to "specification-driven development"—writing mathematically precise specs that actually match human intent without subtle loopholes.
  - Commenters questioned why Anneal targets Lean 4 rather than Rust-native verification tools like Flux (refinement types), Creusot, Verus, or Aeneas+Charon, and raised concerns about LLVM backend trust (suggesting CakeML-style end-to-end approaches) and trusting a fast-moving, agent-assisted codebase.
  - Practitioners highlighted incremental adoption (leaving some `unsafe` blocks as comments or external crate assumptions logged in the TCB audit log) and layering Lean proofs with TLA+ or Quint service models as practical paths forward.

8. Connections
- **Rust Formal Verification Ecosystem (Kani, Verus, Creusot, Flux, Aeneas)**: Anneal enters an active space of Rust verifiers; unlike refinement-type approaches (Flux) or macro-embedded SMT verifiers (Verus/Creusot), it embeds `rustc` MIR directly into Lean 4 to leverage Lean's proof assistant ecosystem and theorem libraries.
- **Separation of Proof Search and Proof Checking (Proof-Carrying Code / LCF Architecture)**: Follows the classic LCF principle where arbitrary untrusted heuristics or LLM agents can synthesize proofs, while a minimal kernel (`Lean 4`, plus optional `nanoda` and `con-ron` replay) acts as the sole soundness gatekeeper.
- **Differential Fuzzing and Reference Semantics (`Miri` / `MiniRust`)**: Mirrors compiler-verification practices like CompCert and Csmith/YARPGen, pairing formal refinement proofs with differential execution against `rustc` and Tree Borrows Miri to catch semantic model drift.

9. Keywords
Anneal, Rust, Lean 4, Formal Verification, Unsafe Rust, Rust MIR, Trusted Computing Base, Miri, MiniRust, Specification-Driven Development

10. TL;DR
Google's `Anneal` is an alpha formal verifier that lowers `rustc` MIR into Lean 4 to verify `unsafe` Rust code and custom correctness specifications via `cargo anneal verify`.
It isolates soundness in a small sandboxed Trusted Computing Base (`trusted/`) and grounds its MIR semantics through refinement proofs (`lean-miri`, `MiniRust`) plus differential testing against `rustc` and Miri.
Full verification is currently limited to pointer-free scalar code (Profile v1) with out-of-line Lean specs, and still assumes `rustc`'s LLVM backend is bug-free.
