1. Title
Observing BGP during an RPKI outage

2. Source
Author / Organization: Bryton Herdes (Cloudflare) and Ties de Kock (RIPE NCC)
Link: https://blog.cloudflare.com/bgp-during-rpki-outage/
Date: December 18, 2026

3. One-line Summary
During RIPE NCC's November 18, 2026 RPKI trust-anchor renewal mishap, unpatched `Routinator` validators dropped all RIPE-covered VRPs, causing thousands of `Invalid` routes to surface, up to 85 `Valid` prefixes to vanish under fail-closed filters, and widespread eBGP churn from transitive RPKI state communities.

4. Key Points
- **Premature publication triggered the outage**: On November 18, 2026, RIPE NCC's renewed RPKI trust anchor (TA) certificate (`ripe-ncc-ta.cer`, serial `301`) entered publication at 14:10:02 UTC—about 15 minutes before its X.509 `Not Before` validity timestamp of 14:25:43 UTC.
- **Missing failed-fetch fallback for the root**: Under `RFC 9286`, Relying Parties (RPs) retain the last valid manifest when a manifest fetch fails, but no equivalent fallback was defined for the TA certificate itself; because it sits at the root of the tree, a not-yet-valid TA wiped out every Validated ROA Payload (VRP) beneath it.
- **Divergent validator behavior**: `Routinator` (the highest-market-share RP) had not implemented mitigations for not-yet-valid/replayed TA certificates when the incident hit, whereas `rpki-client` had been patched since v9.1 (June 2024). Coincidentally, `RFC 10097`—defining tiebreaking rules for these TA risks—was published on November 18, 2026.
- **Measurement methodology**: The authors analyzed RIPE RIS route collectors (rather than RouteViews, which omits notification and state-change messages needed to track active BGP sessions), restricting the dataset to stable day-long sessions and classifying routes using a pre-incident VRP snapshot.
- **Invalid routes became visible**: With RIPE VRPs missing, previously `Invalid` prefixes transitioned to `NotFound` and thousands of additional `Invalid` announcements (prefix+origin pairs) surfaced in RIS—many carrying the right origin AS but violating ROA `maxLength`.
- **Fail-closed filtering dropped valid traffic**: Although `Valid -> NotFound` transitions should be routing-neutral, up to 85 previously `Valid` prefixes disappeared completely during the outage because upstream networks rejected `NotFound` routes instead of failing open.
- **Transitive BGP communities amplified churn**: Total BGP UPDATE volume spiked far above the surrounding ±10-day baseline; specifically on `Valid` prefixes, networks tagging RPKI validation state in eBGP communities triggered two waves of churn—dropping the `Valid` tag during the outage and re-adding it upon recovery—contrary to `RFC 10102` (`BCP 250`).

5. Deep Dive (Structured Understanding)
Problem
RPKI Route Origin Validation (RPKI-ROV) is now critical not only to routing security but also to Internet routing stability. When a Regional Internet Registry's root trust-anchor certificate becomes temporarily invalid to Relying Parties, any gap in validator fallback semantics, route-filtering posture, or BGP attribute hygiene cascades directly into global BGP convergence.

Approach
1. **Correlate publication logs with validator timelines**: Compare RIPE NCC's TA certificate HTTP/rsync access logs against external validator monitors (`RPKI flutter` and TU Dresden's `ReRPKI`) to pinpoint when RPs fetched the premature cert and when they recovered.
2. **Reconstruct clean BGP state from RIPE RIS**: Filter to stable BGP sessions using full session state-change messages from RIS collectors, then classify prefixes against a pre-incident VRP snapshot to separate expected `Invalid -> NotFound` leaks from unexpected `Valid` withdrawals and attribute churn.
3. **Evaluate operational anti-patterns**: Test whether `Valid` routes lost reachability (evidence of fail-closed `NotFound` filtering) or emitted unnecessary UPDATE waves (evidence of eBGP-propagated RPKI state communities).

Key Insight
Security control-plane outages reveal hidden coupling in the data plane: a 15-minute `Not Before` clock skew at a single RPKI root did not just temporarily relax origin validation—it caused real reachability loss for operators who failed closed on `NotFound` and amplified global BGP UPDATE churn for operators who leaked ephemeral validation states into transitive eBGP communities.

Result / Impact
The empirical analysis reinforces three concrete operational baselines: implement `RFC 10097` and deploy diverse RP implementations, always fail open on RPKI `NotFound` routes (accepting both `Valid` and `NotFound`), and stop propagating RPKI validation states via external BGP communities per `RFC 10102` (`BCP 250`).

6. Why It Matters
- **Infrastructure & Networking**: Provides concrete, production-scale evidence from global BGP collectors showing why fail-open defaults and validator diversity matter whenever a global PKI root sits in the forwarding/control path.
- **Reliability / Observability**: Illustrates a classic distributed-systems failure pattern—an edge case missing from a root object's fallback spec (`RFC 9286` covering manifests but not TA certs), compounded by hidden state propagation across network boundaries.
- **Security / DevSecOps**: Highlights the tension between strict security enforcement (rejecting `NotFound` routes) and availability, demonstrating why partial-deployment protocols must degrade gracefully when validation infrastructure fails.

7. Critical Analysis
- **Unprinted chart totals**: Several figures (peak `Invalid` prefix counts, total BGP UPDATE spike magnitudes, and specific AS numbers tagging `Valid` communities) appear only in embedded charts that are not reproduced as numbers in the text, limiting direct quantitative comparison without inspecting the original graphs.
- **Narrow validator focus**: The authors focus primarily on `Routinator` (and briefly contrast `rpki-client`); while justified by market share, the article does not quantify how other RPs behaved during the 15-minute premature-publication window.
- **Scope limited to RIPE RIS**: Choosing RIPE RIS exclusively for cleaner session-state reconstruction is methodologically sound, though it may slightly undercount visibility or localized `NotFound` drops visible only to RouteViews peers.
- **Root-cause details deferred**: The operational sequence explaining *why* RIPE NCC published the TA certificate 15 minutes before its `Not Before` timestamp is deferred to a separate RIPE Labs post by Job Snijders and Tim Bruijnzeels.

8. Connections
- **Fail-Open vs. Fail-Closed in Partial-Deployment Security (`DNSSEC` / `OCSP` / `RPKI`)**: The outage mirrors longstanding trade-offs in `OCSP` soft-fail vs. hard-fail stapling and `DNSSEC` validation—when validation data expires or fails to fetch, fail-closed policies convert control-plane blips into hard availability outages.
- **Protocol Specification Consistency (`RFC 9286`, `RFC 10097`, `RFC 10102`)**: Directly connects three Internet standards: failed-fetch manifest resilience (`RFC 9286`), TA certificate tiebreaking against replay/not-yet-valid states (`RFC 10097`), and prohibiting transitive BGP community tagging of RPKI validation states (`RFC 10102` / `BCP 250`).
- **Client Diversity and Correlated Outages**: Recommending diverse RPKI validator implementations parallels N-version/multi-client diversity strategies in consensus protocols (e.g., Ethereum execution/consensus clients) and DNS resolvers to prevent a single software bug or missing spec rule from taking down a majority of operators simultaneously.

9. Keywords
BGP, RPKI, Route Origin Validation (RPKI-ROV), RIPE NCC, Trust Anchor, Routinator, rpki-client, RFC 10097, RFC 10102, Routing Security

10. TL;DR
On November 18, 2026, RIPE NCC published a renewed RPKI trust-anchor certificate ~15 minutes before its `Not Before` timestamp; lacking a root-level failed-fetch fallback (now addressed by `RFC 10097`), unpatched `Routinator` validators dropped all RIPE VRPs.
RIPE RIS BGP data showed thousands of previously `Invalid` routes (often wrong `maxLength`) becoming visible as `NotFound`, up to 85 `Valid` prefixes vanishing behind networks that fail closed on `NotFound`, and massive UPDATE churn from networks propagating RPKI state in eBGP communities.
The incident underscores three operational rules: run diverse, `RFC 10097`-patched validators, always fail open by accepting `NotFound` alongside `Valid`, and follow `RFC 10102` (`BCP 250`) by keeping RPKI state out of transitive eBGP attributes.
