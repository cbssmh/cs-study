1. Title
How we built security observability across 100+ clusters

2. Source
Author / Organization: Animesh Dwivedi (Baseten)
Link: https://www.baseten.co/blog/how-we-built-security-observability-across-100-clusters/
Date: December 16, 2026 (updated December 17, 2026)

3. One-line Summary
Baseten standardizes security observability across 100+ clusters on 20+ clouds by designing logs backward from four incident-response questions, stripping sensitive payloads before export, treating telemetry freshness as a security property, and hardening the logging pipeline itself against five attacker behaviors.

4. Key Points
- **Reliability vs. security observability**: Reliability systems track uptime, latency, and bottlenecks, whereas security observability must record who acted, with what credentials, which target was accessed, and whether the action succeeded.
- **Four-question logging baseline**: Baseten maps incident-response questions to concrete telemetry layers—identity-bearing request and admin records, application and model-weight-distribution access logs, and infrastructure logs (Kubernetes audit, host, DNS, and SSH)—centralized into one queryable destination.
- **Exclusion principles to shrink sensitive blast radius**: Logs record metadata without model inputs/outputs ("activity without content"), redact sensitive query parameters at the source, and strip full request/response bodies from selected Kubernetes audit sources before export.
- **Uniform standard across 20+ clouds**: Because cloud provider defaults vary and attackers move across layers, Baseten applies one security-logging standard across all 100+ clusters, layering its own collection policies over provider defaults.
- **Threat-modeling the log pipeline itself**: The architecture explicitly counters five attacker moves: operating in unlogged blind spots (targeted coverage + silence detection), erasing records (off-source export + WORM retention), reading logs (write-only ingestion credentials + source-scoped read access + payload minimization), pivoting through the pipeline (short-lived, single-cluster scoped credentials + network restrictions), and outrunning detection (low-latency ingestion).
- **Freshness as a security property**: Collection, buffering, and ingestion delays consume the incident response window; a pipeline that accepts writes while feeding stale events to detections fails silently, making end-to-end ingestion freshness a primary health metric.
- **End-to-end validation**: Because collection and alerting fail independently, Baseten runs controlled security tests in staging through to responder notification and uses controlled production tests to validate detection logic and regression tests.
- **Reusable 16-item audit checklist**: The post distills the design into a portable checklist grouped under Coverage (questions, attribution, common standard, content), Pipeline (central destination, off-source evidence, WORM protection, delivery, freshness, ingestion/read separation, credential scope, network access), and Use (expected activity, paging, validation).

5. Deep Dive (Structured Understanding)
Problem
Running multi-cloud GPU infrastructure across 100+ clusters on 20+ cloud providers creates inconsistent default logging and large cross-layer attack surfaces. Naive logging either misses attacker movement across weak clusters, exposes sensitive customer/model data by shipping raw payloads, or treats the logging pipeline as passive plumbing that attackers can evade, tamper with, read, or pivot through.

Approach
1. **Work backward from investigation questions**: Define the exact telemetry required to attribute actors, credentials, sensitive data paths, and infrastructure changes across every cluster, then strip content payloads (prompts, outputs, sensitive query parameters, and selected Kubernetes audit bodies) at the source.
2. **Centralize while enforcing least-privilege separation**: Ship all layers and cloud providers into a single queryable store so cross-layer activity can be correlated, while splitting write-only ingestion credentials from source-scoped read access and restricting telemetry endpoint reachability via network policy.
3. **Protect integrity and validate liveness**: Export logs off-source with WORM retention, monitor for unexpected silence and ingestion delay ("freshness"), and verify both delivery and alerting through controlled staging and production tests.

Key Insight
Security telemetry is only trustworthy if the logging pipeline itself is treated as part of the threat model—separating write and read authority, verifying silence and latency ("freshness") alongside availability, and limiting what enters the pipeline reduces both blind spots and the value of stealing logs.

Result / Impact
The design gives Baseten's security, infrastructure, and platform teams a consistent multi-cloud observability baseline that supports automated triage (including an AI investigator that assigns priority and pages on-call responders) and provides a vendor-neutral 16-point audit checklist for other engineering teams.

6. Why It Matters
- **Security / DevSecOps**: Frames log pipelines as high-value attack surfaces rather than neutral infrastructure, turning abstract defense-in-depth advice into concrete controls (write-only ingestion, off-source WORM exports, short-lived per-cluster credentials, and silence detection).
- **Reliability / Observability**: Highlights why uptime metrics for telemetry pipelines are insufficient—ingestion freshness directly bounds incident detection and containment time.
- **Platform Engineering & Cloud / DevOps**: Offers a practical blueprint for enforcing uniform security-logging contracts across heterogeneous multi-cloud Kubernetes fleets where provider defaults cannot be relied on.

7. Critical Analysis
- **High-level architecture, minimal implementation detail**: The post intentionally omits concrete stack choices (log shippers, SIEM/lakehouse backends, WORM storage modes, or Kubernetes audit policy snippets), target freshness latency numbers, and cost trade-offs of centralizing telemetry from 100+ clusters across 20+ clouds.
- **Unexamined forensic trade-offs**: Stripping Kubernetes audit request/response bodies and omitting model inputs/outputs reduces privacy and leak risk, but the post does not discuss cases where missing payload bodies hinder post-incident forensics (for example, distinguishing malicious vs. benign configuration diffs).
- **Opaque automated triage claims**: The article notes that an AI investigator reviews alerts, assigns priority, and pages on-call for critical issues, without providing evidence on false-positive rates, escalation reliability, or safeguards against prompt injection via attacker-controlled log fields.
- **Explicit boundary on source trust**: To its credit, the post candidly acknowledges that off-source exports and WORM retention cannot make a compromised host trustworthy—an attacker controlling a node can still suppress or fabricate subsequent logs, which is why silence detection matters.

8. Connections
- **Zero-Trust Telemetry & Observability Pipeline Security**: Reinforces the broader shift toward hardening telemetry planes with least-privilege ingestion, short-lived workload credentials, and immutable retention (analogous to AWS CloudTrail log-file validation + S3 Object Lock Compliance Mode).
- **Detection-as-Code & Purple-Team Validation**: Running controlled security events through staging and production mirrors Atomic Red Team and continuous detection-testing practices, catching silent breaks between log shippers, parsers, and alerting rules.
- **Multi-Cloud Control-Plane Standardization**: Parallels how multi-cloud Kubernetes platforms standardize ingress, identity, and policy layers above cloud-provider defaults so security posture does not degrade to the weakest provider's baseline.

9. Keywords
Security Observability, Multi-Cloud Kubernetes, Log Pipeline Security, WORM Retention, Ingestion Freshness, Kubernetes Audit Logs, Least-Privilege Ingestion, Silence Detection, DevSecOps, Incident Response

10. TL;DR
Baseten standardizes security logging across 100+ clusters on 20+ clouds by capturing actor, credential, target, and infrastructure metadata while stripping sensitive payloads (model I/O, query secrets, selected Kubernetes audit bodies) at the source.
The post treats the log pipeline itself as an attack target—countering blind spots, log deletion, log theft, credential pivoting, and latency delays with write-only ingestion, off-source WORM storage, scoped credentials, silence detection, and ingestion freshness tracking.
It closes with a reusable 16-item audit checklist across Coverage, Pipeline, and Use, though it leaves concrete tooling, freshness SLO numbers, and AI-triage reliability metrics unspecified.
