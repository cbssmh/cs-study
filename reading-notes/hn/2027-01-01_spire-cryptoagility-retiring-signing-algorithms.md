1. Title
When can you retire a signing algorithm?

2. Source
Author / Organization: Andrés Vega and Ryan Hurst (Messier 42 / CNCF Blog)
Link: https://www.cncf.io/blog/2026/12/25/when-can-you-retire-a-signing-algorithm/
Date: December 25, 2026

3. One-line Summary
Using SPIRE `1.16.1` (`ML-DSA`) and `1.17.0` (`P-256` -> `P-384` default) as concrete examples, this post shows that true cryptoagility is measured by how few application releases you must coordinate—and that a legacy signing algorithm is not retired when you stop issuing it, but only when every downstream verifier demonstrably rejects it.

4. Key Points
- **Cryptoagility as coordination cost**: Changing how credentials are signed is constrained by the slowest consuming service on its own release schedule; a practical measure of cryptoagility is how many independent releases must be coordinated.
- **SPIRE `1.17.0` default rotation hazard**: Released December 21, 2026, SPIRE `1.17.0` changed the default signing curve from `P-256` (`ES256`) to `P-384` (`ES384`). A verifier accepting only `ES256` appears healthy immediately after the upgrade and fails only when it receives its first rotated `ES384` token.
- **Decoupling identity and TLS mechanics**: SPIFFE IDs remain constant across key and algorithm rotations, preserving authorization policies. One adopter issuing `40 million` workload certificates/day replaced diverging Go and Java authentication libraries by moving mTLS into `Envoy`, allowing TLS and algorithm updates via proxy rollout instead of thousands of app rebuilds.
- **Mosca's inequality in operations**: Migration duration plus required data-confidentiality lifetime must stay below the cryptographic-break horizon; compressing a migration from `3 years` to `1 year` buys `2 years` of safety margin.
- **Short lifetimes don't stop forgery**: Short-lived tokens shrink the window for a *stolen* credential, but offer little protection if an adversary can *forge* a fresh valid signature.
- **Concrete regulatory deadlines**: Under U.S. Executive Order `14412`, civilian federal agencies face `December 31, 2030` for post-quantum key establishment and `December 31, 2031` for digital signatures. `NIST IR 8547` (finalized October 2026, Table 2) deprecates ECDSA after `2030` and disallows it after `2035`—and moving from `P-256` to `P-384` does not change either date. The UK NCSC advises completing highest-priority migrations by `January 1, 2031`.
- **Two-signature certificate check and payload bloat**: SPIRE `1.16.1` added `ML-DSA` support for both `X.509-SVIDs` and `JWT-SVIDs`. Teams must verify *both* signatures in X.509 (CA signature vs. leaf TLS-handshake key) and test whether larger `ML-DSA` tokens fit inside gateway HTTP header limits.
- **Global-setting bottleneck**: In SPIRE `1.17.0`, a single server setting controls the signing algorithm for all issued JWT-SVIDs regardless of audience—preventing a sender from keeping `RSA` for one lagging partner (e.g., six months behind) while switching another ready partner to `ML-DSA`.
- **Verifier-side retirement test**: After rotating away from `RSA` and letting the last `RSA` token expire, send two fresh, otherwise valid tokens (one `ML-DSA`, one `RSA`) to each receiving service: retirement is only complete when every verifier accepts `ML-DSA` and actively rejects `RSA`.

5. Deep Dive (Structured Understanding)
Problem
Switching cryptographic signing algorithms across distributed microservices and external partners rarely fails inside the issuer—it fails in the long tail of verifiers running pinned libraries, hardcoded allowlists (`ES256` only), stale public-key caches, or tight HTTP header limits. Because old credentials keep working until rotation, upgrades mask incompatibilities until production outages hit.

Approach
1. **Decouple identity and crypto enforcement from app code**: Anchor authorization on stable names (`SPIFFE ID`) rather than keys, and terminate mTLS in a sidecar/proxy (`Envoy`) so algorithm changes ship without rebuilding every Go/Java service.
2. **Stage issuer-verifier rollouts cleanly**: Publish the new public key before issuing signatures under it, test `ML-DSA` token sizes against gateway header limits, and check both CA and leaf signatures on `X.509-SVIDs`.
3. **Verify negative rejection on every audience**: Treat algorithm retirement as a *verifier-enforcement* milestone—confirm with live test tokens addressed to each partner/service that the new algorithm passes and the retired algorithm is rejected.

Key Insight
Issuing a new signing algorithm (`ML-DSA` or `ES384`) is easy; *retiring* the old one (`RSA` or `ES256`) is the hard operational problem. Short token TTLs bound theft risk, not forgery risk—so until the final verifier stops accepting the legacy algorithm, the organization still carries its weakest-link security exposure.

Result / Impact
Operators running SPIRE/SPIFFE gain a crisp operational definition of cryptoagility, concrete migration caveats (`1.17.0`'s single global JWT-SVID signing setting, dual X.509 signatures, HTTP header sizing), and an exact acceptance test for retiring classical signing algorithms ahead of `2030`–`2035` compliance deadlines.

6. Why It Matters
- **IT Risk / Governance & Security**: Translates abstract PQC deadlines (`EO 14412`, `NIST IR 8547`, UK NCSC) into concrete procurement and engineering timelines—noting that vendors must deliver compliant releases a year or more ahead of customer deployment cutoffs.
- **Platform Engineering & Cloud Identity**: Highlights why centralizing mTLS and credential verification in infrastructure proxies (`Envoy` + `SPIRE`) pays huge dividends during emergency cryptographic rotations compared to polyglot app SDKs.
- **Reliability / API Design**: Captures a classic delayed-failure pattern during upgrades—systems with hardcoded algorithm allowlists look healthy after a server upgrade and crash only on the next key rotation.

7. Critical Analysis
- **Concise conceptual guide, light on implementation specifics**: The article explains *what* to test (dual X.509 signatures, header limits, fresh-token rejection tests) without providing SPIRE config snippets, exact `ML-DSA` JWT/X.509 byte sizes, or Envoy/HTTP header limit numbers.
- **Real SPIRE limitation highlighted, no workaround given**: Pointing out that SPIRE `1.17.0` uses one global signing-algorithm setting for all JWT-SVID audiences is a major operational insight for multi-partner migrations, though the authors do not explain how teams work around it today (e.g., separate trust domains, multiple SPIRE servers, or external token-exchange brokers).
- **Single-instance vs. composite/hybrid nuance**: The post notes hybrid key exchange between SPIRE agents and servers in the P.S., but its JWT-SVID scenario swaps directly from `RSA` to `ML-DSA` without weighing composite/dual-signed tokens against raw `ML-DSA`.

8. Connections
- **Meta's PQC Migration Strategy (Dec 2026)**: Complements Meta's focus on *key-store defaults, daily inventory, and automated PR/agent guardrails* by examining the *verifier-side retirement tail* across independently operated partners and workload-identity consumers.
- **Proxy-Offloaded Security Boundaries (`Envoy` / Sidecars)**: Reinforces the same centralization lesson seen across service meshes—moving mTLS and credential verification out of diverging Go/Java application libraries into a shared proxy turns thousands of coordinated app deploys into one infrastructure rollout.
- **Expand-and-Contract Migrations (Databases & APIs)**: Mirrors standard zero-downtime schema migrations (`add new column -> dual-write/accept both -> verify readers switched -> drop old column`), applying the exact same discipline to cryptographic algorithms where "dropping the old column" means confirming every verifier rejects `RSA`/`ES256`.

9. Keywords
SPIRE, SPIFFE, Cryptoagility, Post-Quantum Cryptography, ML-DSA, P-384, NIST IR 8547, Executive Order 14412, Envoy, Workload Identity

10. TL;DR
Cryptoagility is measured by how few application releases you must coordinate to retire an old algorithm; moving mTLS off diverging app libraries into `Envoy` behind stable `SPIFFE ID`s lets infrastructure upgrade signing algorithms without rebuilding thousands of services.
In SPIRE `1.17.0` (which switched defaults from `P-256` to `P-384`) and `1.16.1` (`ML-DSA` support), operators face subtle traps: `ES256`-only verifiers fail only on rotation, X.509 certificates involve two signatures (CA and leaf), larger `ML-DSA` tokens can hit HTTP header limits, and a single global JWT-SVID setting blocks phased partner rollouts.
Ahead of `2030`–`2035` mandates (`EO 14412`, `NIST IR 8547`, UK NCSC), remember that `P-384` does not extend ECDSA's deprecation date—and `RSA` is retired only when a live test sending both an `ML-DSA` token and an `RSA` token confirms every verifier accepts the new and rejects the old.
