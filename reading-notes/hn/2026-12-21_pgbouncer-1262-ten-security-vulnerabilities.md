1. Title
PgBouncer 1.26.2 — "Ten for the price of one" (Changelog)

2. Source
Author / Organization: PgBouncer Authors
Link: https://www.pgbouncer.org/changelog.html
Date: December 15, 2026
HN discussion: https://news.ycombinator.com/item?id=50928992

3. One-line Summary
PgBouncer 1.26.2 patches 10 CVEs spanning authentication bypasses (including accepting `md5` for NULL `auth_query` passwords and empty SCRAM passwords), cross-tenant connection-pool smuggling, privilege escalation to `auth_user`, memory-safety bugs, and single-threaded DoS conditions.

4. Key Points
- **Literal `"md5"` password bypass (`CVE-2026-145678`)**: Across PgBouncer 1.6.0–1.26.1, when `auth_query` returned a `NULL` password (such as roles past `VALID UNTIL` with the default query, or passwordless roles), PgBouncer stored the literal string `md5` as the password and accepted `md5` as valid across `plain`, `md5`, and `scram-sha-256`—defeating the earlier `CVE-2025-2291` fix.
- **Wrong HBA rule on replication (`CVE-2026-145679`)**: In 1.25.0–1.26.1 with `auth_type = hba` and `ldap` rules for non-replication connections, PgBouncer evaluated the wrong rule for replication connections, letting unauthenticated clients log in as any user absent from `auth_file`.
- **Empty SCRAM password accepted (`CVE-2026-145680`)**: Before 1.26.2, `scram-sha-256` accepted an empty password for users whose stored password was empty (passwordless `auth_file` entries, reloaded removals, or missing `auth_query` rows for entries like the built-in `pgbouncer` user).
- **Privilege escalation to `auth_user` (`CVE-2026-145682`)**: PgBouncer resumed client login before unlinking the client from the `auth_user` server connection used to run `auth_query`. Pipelined login traffic could complete while still bound to that connection, running queries as `auth_user` under `plain`, `trust`, `cert`, and `peer` (`md5`, `scram-sha-256`, and `pam` were unaffected).
- **Cross-user/cross-database packet smuggling (`CVE-2026-145683`)**: In `transaction` and `statement` pooling modes (default `session` mode was unaffected), PgBouncer could return a server connection to the pool mid-packet (e.g., a large `CopyData` message), forwarding trailing bytes to whichever pooled slot—potentially another user and database—reused that slot next.
- **Prepared-statement OOM double-free (`CVE-2026-145681`)**: In 1.21.0–1.26.1 with `max_prepared_statements` enabled, an OOM error while handling `Parse` could double-free prepared-statement state and return a desynced server connection to the pool instead of closing it.
- **Incomplete prior stack-overflow fix (`CVE-2026-145685`)**: The fix for `CVE-2026-6665` in 1.25.2 was incomplete; a malicious backend sending a SCRAM `server-first-message` with a long nonce could still trigger up to a 45-byte stack buffer overflow.
- **Use-after-free and single-threaded DoS bugs (`CVE-2026-145684`, `CVE-2026-145686`, `CVE-2026-145687`)**: Killing or removing a database could leave a waiting client pointing to a freed pool; over-long clear-text passwords against SCRAM-stored users (and LDAP/PAM truncation) could hang or crash PgBouncer (crash requires raised `max_packet_size`); and large `StartupMessage` packets with over-long usernames triggered a UAF read when `log_connections` was enabled (1.23.0–1.26.1).

5. Deep Dive (Structured Understanding)
Problem
A PostgreSQL connection pooler sits directly on the authentication, protocol-framing, and multi-tenant multiplexing boundary—and PgBouncer is a single-threaded C event loop. Any flaw in how it represents missing credentials, binds client/server ownership during state transitions, tracks packet boundaries across pooled slots, or handles error/OOM paths becomes a systemic auth bypass, cross-tenant data leak, or global outage.

Approach
1. **Harden authentication sentinel and empty-value handling**: Reject `NULL`/empty passwords under `auth_query` and `scram-sha-256` explicitly instead of letting placeholder strings (`md5`) or empty buffers satisfy verification, validate HBA rules cleanly for replication connections, and reject over-long passwords before cryptographic checks.
2. **Enforce strict ownership and packet boundaries**: Unlink the `auth_user` server connection *before* resuming client login, prevent returning a backend socket to the pool while a client packet is still being forwarded, and close connections cleanly if OOM leaves prepared-statement tracking inconsistent.
3. **Eliminate C memory-safety gaps**: Reject long SCRAM server nonces, clear waiting-client references on `KILL`/config-reload pool teardown, and fix `StartupMessage` username lifetime issues under `log_connections`.

Key Insight
Every critical defect in PgBouncer 1.26.2 maps to one of three database-proxy invariants: (1) *never represent "missing/invalid credential" as an in-band string*, (2) *never release or hand off a pooled connection across a partial protocol frame or incomplete auth transition*, and (3) *never optimize state variables away in security-critical C state machines*.

Result / Impact
Operators running any PgBouncer 1.x release—especially those using `auth_query`, `transaction`/`statement` pooling, `hba` with LDAP, `scram-sha-256`, or `max_prepared_statements`—must upgrade immediately to 1.26.2 (and note that 1.26.0/1.26.1 also patched 6 other CVEs earlier in 2026).

6. Why It Matters
- **Databases & Backend Engineering**: Demonstrates that a connection pooler is not transparent plumbing—its authentication, pooling-mode, and prepared-statement layers create their own multi-tenant security perimeter.
- **Security / DevSecOps**: Catalogs textbook real-world failure classes in one concise primary source: in-band sentinel confusion (`NULL` -> `"md5"`), empty-secret acceptance, incomplete CVE fixes (`CVE-2026-6665`), and connection-ownership race bugs in pipelined protocols.
- **Reliability / Platform Engineering**: Highlights the blast radius of a single-threaded C proxy—unauthenticated DoS packets (`CVE-2026-145686`, `CVE-2026-145687`) or pool teardown bugs (`CVE-2026-145684`) take down every client and database sharing that PgBouncer instance.

7. Critical Analysis
- **Terse changelog format omits root-cause diffs**: As a release changelog rather than a full security advisory, it does not provide CVSS scores, discoverer credits, exploit preconditions in code-level detail, or links to the exact patch commits.
- **Recurring cluster of 2026 CVEs**: Reading upward in the same changelog reveals 16 CVEs fixed across 1.26.0 (3), 1.26.1 (3), and 1.26.2 (10) within three months—plus 4 more in 1.25.2—reflecting heavy recent scrutiny of PgBouncer's SCRAM, startup-packet, and pooling state machines and underscoring the need for rigorous regression/fuzz testing.
- **Unanswered config-specific mitigation guidance**: Aside from noting unaffected authentication or pooling modes, the changelog does not list interim mitigations for teams that cannot upgrade immediately (such as disabling `auth_query` or verifying `VALID UNTIL` handling in custom queries).
- **HN community perspective**:
  - Commenters noted that `CVE-2026-145678` occurred because `"md5"` is not a valid MD5 hash, yet PgBouncer fell back to treating non-hash values as plaintext—and highlighted how surprising it was that this also broke `scram-sha-256` and defeated the `CVE-2025-2291` fix.
  - Several practitioners emphasized that `CVE-2026-145682` and `CVE-2026-145683` expose architectural risks where connection ownership and protocol framing act as security boundaries, suggesting state-machine-based property testing across all transitions.
  - Others debated whether long-running app servers truly need an external C proxy pooler versus per-process pooling—agreeing that proxies like PgBouncer remain essential primarily for ephemeral/serverless/CGI workloads, high-fanout fleets, and failover connection holding.

8. Connections
- **Earlier 2026 PgBouncer CVEs (`1.25.2`, `1.26.0`, `1.26.1`)**: Directly extends a multi-release audit wave that previously caught `CVE-2025-12819` (`search_path` SQL injection via `auth_query`), `CVE-2026-6668`/`CVE-2026-107348` (packet-buffer integer overflows), and `CVE-2026-107350` (second `StartupMessage` SCRAM auth bypass).
- **In-Band Sentinel Anti-Pattern in Auth Systems**: Storing `"md5"` to represent a `NULL` password parallels classic sentinel bugs where fallback strings or unparsed states silently become valid credentials instead of failing closed.
- **State-Machine Smuggling Across Shared Connections**: `CVE-2026-145683` (mid-`CopyData` slot release) is the database-protocol analogue of HTTP request smuggling across reused backend keep-alive connections—where a framing mismatch lets one client's trailing bytes execute inside another client's security context.

9. Keywords
PgBouncer, PostgreSQL, Connection Pooling, Security Vulnerabilities, Authentication Bypass, CVE-2026-145678, CVE-2026-145683, SCRAM-SHA-256, Protocol Smuggling, Memory Safety

10. TL;DR
PgBouncer 1.26.2 fixes 10 security vulnerabilities affecting authentication, multi-tenant isolation, memory safety, and availability—most notably `CVE-2026-145678`, where a `NULL` password from `auth_query` became the valid literal password `md5` across `plain`, `md5`, and `scram-sha-256` (defeating `CVE-2025-2291`).
Other critical fixes close `auth_user` privilege escalation during pipelined logins (`CVE-2026-145682`), cross-user/cross-database `CopyData` smuggling in `transaction`/`statement` pooling (`CVE-2026-145683`), empty SCRAM password acceptance (`CVE-2026-145680`), an incomplete SCRAM stack-overflow patch (`CVE-2026-145685`), and single-threaded DoS/UAF bugs.
Because this marks 16 CVEs fixed across PgBouncer 1.26.0–1.26.2 alone, teams relying on PgBouncer as a shared authentication or multiplexing proxy should upgrade immediately and treat pooler state transitions as a first-class security boundary.
