1. Title
Synthetic monitoring for a checkout flow: From 20 alerts to 4

2. Source
Author / Organization: Jeffrey Rengifo (Elastic Observability Labs)
Link: https://www.elastic.co/observability-labs/blog/synthetic-monitoring-checkout-alerts-slo
Date: December 30, 2026

3. One-line Summary
Replaying a week of simulated checkout failures across ICMP, TCP, HTTP, and Playwright browser monitors shows that health checks and ICMP miss real customer outages, while scoping alerts to multi-location quorum (`locationsThreshold: 2`), recurring maintenance windows, and an error-budget SLO cuts paging noise from 20 alerts to 4 without missing either outage.

4. Key Points
- **Layer-by-layer blind spots**: Across the Bean Box sample store (Node.js checkout + TCP payment gateway), `ICMP` only verifies the hosting edge answers ping, `HTTP /health` (`200`, `status == "ok"`) never touches the gateway or client JS, `TCP` verifies a port only if payload assertions (`check.send: "PING\n"`, `check.receive: "PONG"`) are set, and a Playwright browser journey verifies the actual user-facing path.
- **Health checks stayed green during both outages**: During Thursday's 10-minute payment gateway outage and Friday's 15-minute `checkout.js` failure (where the page still returned HTTP `200` but `Place order` stayed disabled), both `HTTP /health` and `ICMP` stayed green across all three locations (`US East`, `Germany`, and a Private Location `office-network`). Only the TCP monitor and browser journey caught the gateway outage, and only the journey caught Friday's broken JS (`expect toBeEnabled` failure with screenshot).
- **Why default rules cause alert fatigue**: The default per-monitor, per-location status rule fired `20` alerts over the replayed week—`8` from the two real outages (`5` Thursday, `3` Friday) and `12` false positives (`5` planned gateway maintenance, `3` single-location office network blips, and `4` random background `5%` `503`s).
- **Scoped multi-location quorum rule (`20 -> 4`)**: Disabling the default rule (`alert.status.enabled: false`) and scoping a custom rule to `numberOfChecks: 3`, `downThreshold: 2`, `locationsThreshold: 2`, `groupBy: "none"`, and `recoveryStrategy: "firstUp"` plus a recurring maintenance window reduced total alerts from `20` to `4` (`2` Thursday, `1` Friday, `0` maintenance, `0` office network, `1` random Sunday double-location `503`). A rerun of the companion notebook produced `17` default alerts versus `4` scoped alerts.
- **Faster detection even with higher check frequency**: The scoped TCP alert opened `0.9` minutes into Thursday's outage (naming the gateway directly), and the browser journey alert opened `3.9` minutes into Friday's outage—even though the scoped setup ran checks twice as often (browser every `5 min` vs `10 min`, lightweight every `1 min` vs `3 min`).
- **Offload chronic flakiness to an SLO**: Instead of paging on every transient `5%` `503`, a 7-day `99%` Occurrences SLO tracks the journey's final check attempts (retest-recovered failures and maintenance windows do not burn budget). Outside the two outages, `12` of `86` journey checks (~`1 in 7`) ended down while generating only one alert.
- **Real product caveat uncovered**: On Elastic Cloud Hosted `9.5.6`, attaching a one-off maintenance window broke monitor execution across every location (`kibana#297010`); only recurring maintenance windows worked safely.

5. Deep Dive (Structured Understanding)
Problem
Teams running synthetic monitors face two opposing failures simultaneously: shallow probes (`ICMP` and `/health`) stay green while customers cannot complete critical user flows (e.g., HTTP `200` pages with broken JavaScript or dead downstream TCP dependencies), whereas naive default alerting pages engineers per monitor and per probe location—turning planned maintenance, flaky corporate paths, and low-rate background `503`s into noisy false alarms.

Approach
1. **Monitor what the customer actually depends on**: Pair one end-to-end Playwright browser journey (asserting visible enabled UI controls like `toBeEnabled` on `Place order`) with protocol-level dependency checks (`TCP` `PING`/`PONG`), keeping `ICMP` and `/health` strictly as supplemental context.
2. **Shift alert semantics from "any location failed once" to multi-location quorum**: Use `downThreshold: 2` of `3` checks (where automatic retests count toward the window) across `locationsThreshold: 2`, group failing locations into one alert (`groupBy: "none"`), and attach recurring maintenance windows for scheduled provider downtime.
3. **Separate urgent paging from chronic reliability debt**: Let the scoped status rule ignore isolated background `503`s, and capture them in a rolling 7-day Occurrences SLO (plus optional burn-rate alerts) and Real User Monitoring (RUM) for unscripted browser/region failures.

Key Insight
Alerting quality improves dramatically when you decouple *signal depth* (synthetic journeys + payload-verified dependency probes catch real outages) from *paging criteria* (multi-location quorum + maintenance suppression + SLO error budgets stop single-path blips and background noise from waking on-call engineers).

Result / Impact
In the reproducible lab replay (`Elastic Cloud Hosted 9.5.6`, `@elastic/synthetics 1.29.0`, Playwright `1.64.1`), total weekly alerts dropped by `80%` (`20` -> `4`), planned maintenance and single-location office-network noise fell to `0`, and both genuine outages still paged within `0.9` and `3.9` minutes respectively.

6. Why It Matters
- **Reliability / Observability**: Provides an empirical, reproducible demonstration of why HTTP `200` liveness probes fail on modern JS-heavy frontends and why per-location synthetic alerting produces severe alert fatigue.
- **SRE / Incident Management**: Operationalizes the standard split between *symptom-based paging* (multi-location quorum on user-critical journeys) and *budget-based tracking* (SLOs for intermittent background `503`s).
- **Platform / DevOps Testing**: Shows how Git-managed synthetic projects (`@elastic/synthetics push`) and CI-checked alert rules keep monitoring configs versioned alongside application flows.

7. Critical Analysis
- **Vendor-specific implementation**: Commands, rule JSON (`xpack.synthetics.alerts.monitorStatus`), ES|QL noise measurement, and the `kibana#297010` bug are tied to Elastic Observability `9.5.6`—though the core quorum/SLO/probe-layering patterns generalize cleanly to Datadog, Grafana Cloud, Prometheus Blackbox Exporter, or Checkly.
- **Compressed replay distorts SLO percentages**: Compressing seven days into three hours (`1 day = 25 min`) kept outages at real durations (`10` and `15 min`), inflating the reported SLO burn (`77.5%` achieved against `99%` objective). The author correctly notes that in a real week, `25 min` of outage is only ~`0.25%` of availability.
- **Multi-location quorum blind spot**: Setting `locationsThreshold: 2` cleanly suppresses single-office network blips, but would intentionally *not* page during a genuine regional outage affecting only one customer region (e.g., `eu-central` only) unless paired with region-scoped SLOs or RUM.
- **Synthetic journey maintenance cost & coverage**: Playwright flows detect only the exact path scripted and can break on benign UI selector changes; using `data-testid` helps, but RUM remains necessary to catch browser-specific or unscripted edge cases.

8. Connections
- **Symptom-Based Alerting & Google SRE Workbook**: Directly mirrors SRE guidance to page on user-visible symptoms (failed checkout button, dead payment gateway) with high signal-to-noise rather than shallow host pings (`ICMP`) or individual transient errors.
- **Multi-Window / Multi-Location Quorum Patterns**: Applying `locationsThreshold: 2` and `downThreshold: 2/3` plays the exact same noise-filtering role in black-box monitoring that quorum/consensus rules play in distributed health checking and load-balancer ejection.
- **Complementary Synthetic Monitoring + RUM**: Reinforces that synthetic journeys verify *availability of known critical paths proactively*, whereas OpenTelemetry/RUM captures *real user cohorts, unscripted journeys, and regional latency tails* reactively.

9. Keywords
Synthetic Monitoring, Alert Fatigue, SLO, Error Budget, Playwright, Observability, SRE, Incident Management, Elastic Synthetics, Health Checks

10. TL;DR
Replaying a week of simulated checkout failures across `ICMP`, `TCP`, `HTTP /health`, and Playwright browser monitors showed that `ICMP` and `/health` stayed green through both real outages—only a payload-verified `TCP` check (`PING`/`PONG`) caught the payment gateway outage, and only the Playwright journey caught a `15-min` broken `checkout.js` returning HTTP `200`.
The default per-location status rule fired `20` alerts (`12` false positives from maintenance, an office-network blip, and `5%` background `503`s), whereas a multi-location quorum rule (`2/3` checks across `>=2` locations, `groupBy: "none"`) plus a recurring maintenance window cut alerts to `4` while still paging in `0.9 min` and `3.9 min`.
Chronic background `503`s are pushed to a 7-day `99%` Occurrences SLO (though `locationsThreshold: 2` trades away single-region outage paging, and Kibana `9.5.6` has a known bug `kibana#297010` breaking one-off maintenance windows).
