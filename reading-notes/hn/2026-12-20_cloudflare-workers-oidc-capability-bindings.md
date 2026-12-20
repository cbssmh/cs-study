1. Title
You can't leak an OIDC token your Worker never sees: OIDC bindings for Workers

2. Source
Author / Organization: Eric Falcão, André Cruz, and Brendan Irvine-Broque (Cloudflare)
Link: https://blog.cloudflare.com/oidc-workers-bindings/
Date: December 16, 2026

3. One-line Summary
Cloudflare extended Workers capability bindings across cloud boundaries with `federated_credentials` and `oidc_tokens`, using isolate separation and distinct OIDC issuers so external-provider JWTs and short-lived credentials never enter application Worker memory.

4. Key Points
- **Two open-beta bindings**: `federated_credentials` exposes a scoped `fetch()` API for built-in providers (AWS, Google Cloud, Anthropic, and OpenAI), whereas `oidc_tokens` exposes `getToken()` to return raw signed OIDC JWTs for custom providers or internal APIs.
- **Why standard OIDC and egress proxies still leak secrets**: Even without static API keys, standard OIDC keeps both the platform-signed JWT and the exchanged temporary credential in userland or proxy memory—exposing them to accidental logging, SSRF/302 redirect replay, supply-chain attacks, and prompt-injection exfiltration.
- **Out-of-isolate four-step execution**: When a Worker calls `env.<BINDING>.fetch()`, a separate runtime isolate validates the URL (HTTPS only, no custom ports/userinfo, provider host allowlist), signs a 5-minute JWT and exchanges credentials on cache miss, sets `redirect: "manual"` while stripping caller auth headers and query-string tokens, and injects provider auth (AWS SigV4, Bearer token, or `X-Serverless-Authorization`).
- **Separate issuers enforce non-extractability**: `federated_credentials` signs under `https://oidc.cloudflare.com/accounts/<ACCOUNT_ID>/federated` while `oidc_tokens` signs under `https://oidc.cloudflare.com/accounts/<ACCOUNT_ID>`. By trusting only the `/federated` issuer in AWS/cloud IAM policies, even an attacker with a compromised deploy token cannot swap in an `oidc_tokens` binding to exfiltrate raw JWTs or STS credentials.
- **Hijack-resistant and environment-scoped subjects**: Each Worker gets a permanent `<WORKER_ID>` on first deploy (preserved on rename, changed on delete/recreate) so name reuse cannot hijack IAM roles. Preview deployments do not inherit production bindings and emit `worker:<WORKER_ID>:preview:<PREVIEW_ID>`, while upcoming remote local-dev bindings emit `worker:<WORKER_ID>:dev`.
- **Gateway Worker pattern for custom providers**: For unsupported services (illustrated with Azure Blob Storage using `alg: "RS256"` and `workersDev: false`), teams isolate `oidc_tokens` inside a private gateway Worker accessed via Service bindings or Workers RPC, preserving the same non-extractable boundary for downstream app Workers.
- **Post-quantum migration boundary**: Tokens currently use classical `ES256` or `RS256`; centralizing signing, JWKS publication, and token exchange in the runtime positions fleets to adopt `ML-DSA` (`RFC 9964`) once Cloudflare (targeting Q2 2027) and major cloud/AI providers support post-quantum JWT verification—without rewriting app auth libraries.

5. Deep Dive (Structured Understanding)
Problem
Replacing static API keys with OIDC workload identity shortens credential lifetime but still places two live secrets (the IdP-signed JWT and the external provider's temporary token) in application or egress-proxy memory. In serverless apps, supply-chain-heavy JavaScript projects, and AI agent sandboxes, accidental logging, HTTP redirect replay, or compromised dependencies can exfiltrate those tokens before expiry—and every team ends up reimplementing JWT fetching, token exchange, caching, and SigV4 signing.

Approach
1. **Move credential handling across an isolate boundary**: Expose only an `env.<BINDING>.fetch()` capability to the Worker while signing JWTs, caching exchanged credentials, stripping caller auth headers, blocking redirects, and computing provider signatures (such as AWS SigV4) in an isolated runtime context.
2. **Enforce non-extractability cryptographically via split issuers**: Publish distinct `/.well-known/openid-configuration` issuers for non-extractable `federated_credentials` (`/federated`) versus raw `oidc_tokens` (account root), letting external IAM trust policies reject raw-token extraction even if deployment permissions are abused.
3. **Isolate environments and support custom providers cleanly**: Mint distinct `sub` claims for production, Previews, and local dev; for providers lacking built-in support, pair `oidc_tokens` with a non-public gateway Worker and Service bindings/Workers RPC.

Key Insight
True zero-secret workload identity requires pairing *runtime memory isolation* (the app never holds tokens) with *cryptographic issuer separation* (the cloud IAM trust policy refuses raw-token issuers), preventing both runtime exfiltration and deploy-time downgrades back to extractable tokens.

Result / Impact
Developers on Cloudflare Workers can call AWS, Google Cloud, Anthropic, and OpenAI (plus custom providers via gateway Workers) with zero static keys, zero sidecar proxies, and no auth SDK plumbing—while gaining a centralized upgrade path for future `ML-DSA` post-quantum OIDC signatures.

6. Why It Matters
- **Security / DevSecOps**: Advances workload identity from "short-lived secrets in app memory" to capability-style non-extractability enforced jointly by the runtime and cloud IAM trust policies—closing redirect-replay, logging, and deploy-token downgrade vectors.
- **AI Engineering / Secure AI**: Directly addresses a core sandbox problem for autonomous coding agents and MCP integrations: letting untrusted code invoke external LLM APIs or cloud storage without exposing credentials to prompt injection or compromised packages.
- **Platform Engineering & Cloud / DevOps**: Eliminates sidecar egress proxies, custom CA management, and duplicated token-exchange/SigV4 code across repositories, while offering a reusable gateway-Worker pattern for custom enterprise IdPs like Microsoft Entra ID.

7. Critical Analysis
- **Platform lock-in and limited built-in providers**: Today `federated_credentials` supports only four built-in providers (AWS, Google Cloud, Anthropic, OpenAI). Extending the pattern to Azure or internal APIs requires writing, securing, and operating your own `oidc_tokens` gateway Worker—reintroducing custom token-caching and allowlist code.
- **Open-beta maturity and incomplete post-quantum timeline**: Both bindings are in open beta, local-dev remote bindings are not yet shipped, and `ML-DSA` post-quantum OIDC signing remains aspirational until both Cloudflare and downstream cloud/AI providers support verifying it.
- **Operational and abuse boundaries remain**: Preventing token *extraction* does not stop a compromised Worker (or prompt-injected agent) from *abusing* its bound `fetch()` capability within the IAM role's allowed actions and destination host allowlist—so least-privilege IAM policies and input validation remain essential.
- **Product-blog framing**: As an announcement post, it omits internal details on isolate-cache hit rates, cold-start latency overhead of on-miss token exchange, or failure/retry behavior during upstream IdP outages.

8. Connections
- **Object-Capability Security (Capsicum / CHERI / Egress Proxies)**: Applies the classic object-capability model—holding an unforgeable reference (`env.ORDERS_AWS.fetch`) rather than ambient authority (an API key or bearer token)—to cross-cloud HTTP calls.
- **Confused-Deputy & Redirect-Replay Defenses**: Blocking redirects (`redirect: "manual"`), rejecting URL userinfo/custom ports, and stripping incoming `Authorization`/`x-api-key` headers directly neutralize the SSRF and cross-origin credential-forwarding bugs common in DIY proxies.
- **Workload Identity Federation (AWS IRSA / GCP WIF / SPIFFE)**: Builds on the same OIDC trust-policy model used by Kubernetes IRSA and Workload Identity Federation, adding the issuer-split trick to prevent extracting raw JWTs when a workload only needs proxied HTTP access.
- **Post-Quantum Agility (`ML-DSA` / `RFC 9964`)**: Mirrors how managed TLS termination eased prior algorithm transitions (SHA-1 to SHA-256, RSA to ECDSA)—centralizing signing and verification contracts inside the runtime avoids fleet-wide library rewrites.

9. Keywords
Cloudflare Workers, OIDC, Workload Identity, Capability Bindings, Federated Credentials, AWS SigV4, Non-Extractable Credentials, Egress Proxy, Post-Quantum Cryptography, ML-DSA

10. TL;DR
Cloudflare Workers introduced two open-beta OIDC bindings: `federated_credentials` (non-extractable `fetch()` for AWS, Google Cloud, Anthropic, and OpenAI) and `oidc_tokens` (raw `getToken()` for custom providers via private gateway Workers).
Running signing, token exchange, host allowlisting, redirect blocking (`redirect: "manual"`), and SigV4/Bearer injection in a separate isolate—paired with a distinct `/federated` issuer—prevents both runtime leaks and deploy-token downgrades to extractable tokens.
The bindings are currently open beta with four built-in providers and do not prevent *misuse* of an authorized `fetch()` capability, so narrow IAM policies and host/operation scoping remain necessary.
