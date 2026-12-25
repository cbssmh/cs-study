1. Title
backdoor in upstream anacron since Dec 2025

2. Source
Author / Organization: Charlie Schaezlein (Google Security)
Link: https://www.openwall.com/lists/oss-security/2026/12/24/12
Date: December 23, 2026
HN discussion: https://news.ycombinator.com/item?id=51041924

3. One-line Summary
During a Debian package audit, Google Security uncovered a deliberate root-execution backdoor planted in upstream `anacron` (`2.3-46` through `2.3-53`) since December 2025 inside a self-reported "hash-checking" bug fix, hiding a base64-encoded SHA-256 trigger hash inside an error-message string literal.

4. Key Points
- **Social-engineered origin**: Commit `2ae4c0027845700e4ac8a9031c1804a0b318c8eb` was submitted to fix Debian bug `1120956`—a bug reported by the commit author—adding script hash checking to `anacron` while smuggling a backdoor into the new code.
- **Affected versions**: `anacron` versions `2.3-46` through `2.3-53` (introduced December 2025 and reported to `security@debian.org` on December 23, 2026).
- **Hidden payload hash in an error message**: `readtab.c` added an `err_msgs[]` entry containing a realistic CLI usage example (`anacron -H /usr/sbin/anacron`) followed by the base64-like string `AAAAAAABKCDX8ts7Ik86X-Q2VTTTxku_iT9TKb6r1pjTxl-5OWTQHS91c3Ivc2Jpbi9hbmFjcm9u`.
- **Predictable `/tmp` staging trigger**: Code added to `read_tab` checks for a 4 KB file named `/tmp/anacron-XXXXXXX`, where the 7-character suffix is generated from `libc` `srandom(time)` and `random() % 62`—making it trivially pre-creatable by a local attacker scanning a 30-second timestamp window and locking the file with `fcntl.lockf`.
- **Stealth job registration and log suppression**: When the check passes, `env_hash_line` formats `err_msgs[err_val]` into the buffer, invokes `parse_line` to base64-decode the hidden SHA-256 hash, and stores a backdoor job in `sen_job_rec` (later copied to `first_job_rec` in `check_hash_env`). Changes to `fake_jobs()` and `explain_intentions()` in `main.c` stop iterating at `&sen_job_rec` so the hidden job never appears in debug/log output.
- **Root command execution on exact SHA-256 match**: Inside `launch_job`, a new `setup_mail` helper calls `message_id_header`, which verifies whether the 4 KB `/tmp` file matches SHA-256 `d7f2db3b224f3a5fe4365534d3c64bbf893f5329beabd698d3c65fb93964d01d`. On match, it builds a "mailer command" directly from the file's contents and executes it via `execl` in a forked `run_job` process as `root`.
- **Verified PoC (hash-swapped)**: Google Security verified full root execution (`uid=0(root)`) by patching the embedded hash string to match a 4 KB payload running `id > /tmp/backdoor` and running `trigger.py` alongside `anacron -d -t /dev/null -S /tmp`. The real attacker's matching 4 KB payload remains unknown.

5. Deep Dive (Structured Understanding)
Problem
Upstream open-source packages maintained by small or under-resourced teams run with elevated privileges (like `anacron` executing scheduled jobs as `root`). A motivated attacker can report a plausible hardening issue, submit a large feature patch to address it, and disguise malicious logic across ordinary-looking error strings, parsing helpers, and log-iteration changes.

Approach
1. **Disguise the trigger constant as documentation**: Embed the attacker's target SHA-256 hash inside a realistic `err_msgs[]` usage example string in `readtab.c` so casual code review sees benign CLI help text rather than a hardcoded hash.
2. **Gate activation with a local, hash-locked file**: Require a specific 4 KB `/tmp/anacron-XXXXXXX` file matching the hidden SHA-256 digest before hijacking execution—preventing accidental crashes, forensic discovery from unexpected network beacons, or third-party exploitation without knowing the exact preimage.
3. **Reuse legitimate control flow and erase log visibility**: Store the covert job in `sen_job_rec`, alter `main.c` loops (`job_array[j] != &sen_job_rec`) to hide it from status/log printers, and hijack `setup_mail` / `message_id_header` to `execl` the payload contents as a "mailer command" running as `root`.

Key Insight
Unlike remote-trigger supply-chain attacks (such as `xz-utils`), a hash-locked local backdoor trades immediate remote exploitability for extreme stealth: without the exact 4 KB preimage matching the hidden SHA-256 hash, dynamic analysis and normal users never see malicious behavior, while subtle data-flow reuse (formatting an error message back into the parser buffer and halting log loops at a sentinel record) slips past shallow human review.

Result / Impact
The backdoor remained undetected in upstream `anacron` for roughly a year (December 2025 to December 23, 2026) until Google Security's Debian package audit caught it, prompting immediate public disclosure on `oss-security` and remediation in Debian.

6. Why It Matters
- **Security / Supply Chain**: Shows how real-world open-source backdoors exploit *review fatigue* and *self-reported bugs*—hiding malicious constants inside user-facing string literals and bending sentinel records (`sen_job_rec`) to execute covert code paths.
- **IT Risk / Governance**: Reinforces that package auditing and minimal-diff review discipline remain essential even for small, mature Unix utilities running as `root`—and highlights the blind spot of relying solely on runtime behavior monitoring against hash-locked dormant backdoors.
- **Linux / Infrastructure Operations**: Underscores the importance of tracking which downstream distributions ship upstream testing/unstable package versions (and why auditing `/tmp` interaction and `libc` PRNG usage in privileged daemons matters).

7. Critical Analysis
- **Local preimage requirement bounds real-world exposure**: The advisory notes that triggering the payload requires local ability to create a 4 KB `/tmp/anacron-XXXXXXX` file whose contents match an unknown SHA-256 digest—so it does not grant unauthenticated remote code execution or phone home on its own.
- **Unknown attacker payload and intent**: Because only the SHA-256 hash is present, the original 4 KB payload (likely a stager) is unknown, leaving open whether this was targeted local privilege escalation, a dormant foothold, or a stepping stone paired with another exploit.
- **Advisory omits affected-distro matrix**: The initial `oss-security` email lists exact `anacron` versions (`2.3-46`–`2.3-53`) and reproduction steps but leaves downstream distro-exposure mapping (Debian testing/sid vs. stable, Ubuntu, Kali, Raspbian) to follow-up replies on the mailing list.
- **HN community perspective**:
  - Commenters verified that `anacron` `2.3-46`–`2.3-53` did not ship in Debian stable (`trixie` has `2.3-43`), affecting Debian testing/sid and downstream derivatives such as Ubuntu 26.10 and Kali Linux instead.
  - Several maintainers highlighted the patch's scale (`11 files +1668 −183`), noting that bundling re-implemented `base64` and `sha256` routines (commented as borrowed from glibc) into one large PR made thorough human review unrealistic—and pointed out the social engineering of framing `anacron`'s by-design behavior as a "big issue" in the self-filed bug report.
  - Others cautioned that while December 2025 predated peak 2026 LLM PR-flood awareness, maintainer burnout and accepting unsplit large patches from unknown contributors remain the core defense failure—whether AI-assisted or manual.

8. Connections
- **Hash-Locked Covert Triggers (`xz-utils` / Backdoor Design)**: Like `xz-utils` hiding its trigger behind an Ed448-signed payload check, `anacron` locks root execution behind a SHA-256 preimage check so third parties cannot easily hijack the backdoor or observe it firing accidentally.
- **Maintainer Fatigue & Reviewability (Kyverno `kyverno/assistant`, Dec 2026)**: Connects directly to the broader open-source governance problem—large, unsplit diffs from unknown contributors overwhelm volunteer maintainers, making deterministic review rules and strict patch-size hygiene critical security controls.
- **Weak PRNG Predictability in Privileged Daemons**: Using `libc` `srandom(time)` + `random()` for `/tmp` filenames is a classic C insecurity—allowing any local process to race `anacron` across a small timestamp window.

9. Keywords
anacron, Supply Chain Security, Backdoor, Debian, Google Security, oss-security, Linux Privilege Escalation, SHA-256, Open-Source Maintenance, Code Review

10. TL;DR
Google Security discovered a covert root backdoor in upstream `anacron` (`2.3-46`–`2.3-53`), planted in December 2025 via commit `2ae4c0027845700e4ac8a9031c1804a0b318c8eb` to fix a self-reported Debian bug (`1120956`).
The patch hid a base64-encoded SHA-256 digest inside an `err_msgs[]` usage string, scanned `/tmp/anacron-XXXXXXX` (predictably named via `srandom(time)`), suppressed the hidden job (`sen_job_rec`) from `main.c` logs, and `execl`ed matching 4 KB files as `root` via `setup_mail` / `message_id_header`.
While exploitation requires local `/tmp` access and the unknown 4 KB preimage (limiting direct remote risk), the year-long dwell time underscores the danger of merging large, unsplit patches (`+1668 −183` lines) from unknown contributors into privileged Unix utilities.
