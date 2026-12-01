<div align="center">

# Rich Security Research

### Understanding Why Secure Systems Fail

*An independent security research organization producing engineering-focused CVE case studies — analyzing not just what broke, but which engineering decision allowed it to.*

[![Methodology](https://img.shields.io/badge/Methodology-RRM-red?style=flat-square)](./RRM.md)
[![License: CC BY 4.0](https://img.shields.io/badge/License-CC%20BY%204.0-lightgrey.svg?style=flat-square)](./LICENSE)

</div>

---

## What this is

Every CVE writeup on the internet can tell you *what* a vulnerability is. This organization exists to answer a different question: **why did the engineering behind it make sense at the time, and why did it fail anyway?**

Each publication is a case study, not a summary — built around a fixed 12-phase methodology (the **Rich Research Methodology**, or RRM) that treats a vulnerability as evidence of a specific, identifiable engineering decision, traces the trust assumption that broke, and generalizes the failure pattern to other products so the lesson outlives the individual patch.

Read the full methodology: **[`RRM.md`](./RRM.md)**

---

## Repository structure

```
.
├── README.md                  ← you are here
├── RRM.md                     ← the Rich Research Methodology (read this first)
├── CONTRIBUTING.md            ← how to propose or submit a case study
├── ROADMAP.md                 ← published, in-progress, and candidate research
├── LICENSE                    ← CC BY 4.0
│
├── research/                  ← the case studies themselves
│   ├── CVE-2024-42327-zabbix/
│   ├── CVE-2026-23921-zabbix/
│   ├── CVE-2026-27876-grafana/
│   └── CVE-2026-27880-grafana/
│
├── methodology/                ← the standards that define *how* research/ is written
│   ├── architecture.md         ← Phase 3 standard
│   ├── trust-boundaries.md     ← Phase 4 standard
│   ├── evidence-policy.md      ← sourcing & citation standard
│   └── diagrams.md             ← diagramming standard
│
├── templates/                  ← starting points for new case studies
│   ├── vulnerability-template.md
│   ├── diagram-template.drawio
│   └── sequence-template.drawio
│
└── assets/
    └── diagrams/                ← exported static images of Mermaid diagrams
```

---

## Published research

| # | CVE | Product | CVSS | One-line takeaway |
|---|---|---|---|---|
| 001 | [CVE-2024-42327](./research/CVE-2024-42327-zabbix/) | Zabbix | 9.9 Critical | Insufficient permission checks on a `.get` API method allowed unauthenticated-adjacent privilege abuse *(paper pending — see [ROADMAP](./ROADMAP.md))* |
| 002 | [CVE-2026-23921](./research/CVE-2026-23921-zabbix/) | Zabbix | 8.7 High | Unsanitized `sortfield` parameter enabled blind, time-based SQLi in the API service layer *(paper pending — see [ROADMAP](./ROADMAP.md))* |
| 003 | [CVE-2026-27876](./research/CVE-2026-27876-grafana/CVE-2026-27876-grafana-sql-expressions-rce.md) | Grafana | 9.1 Critical | A SQL-compatibility feature's unscoped file-write capability broke an unrelated plugin's filesystem trust assumption, chaining into RCE |
| 004 | [CVE-2026-27880](./research/CVE-2026-27880-grafana/CVE-2026-27880-grafana-openfeature-dos.md) | Grafana | 7.5 High | A new, unauthenticated feature-flag endpoint shipped without input-size bounds, enabling pre-auth memory-exhaustion DoS |

See [`ROADMAP.md`](./ROADMAP.md) for what's in progress and how candidate research is selected.

---

## How to read these publications

Short on time? Read **Phase 1 (Executive Summary)**, **Phase 5 (Hidden Assumptions)**, and **Phase 12 (Generalization)** — those three sections carry the reusable engineering lesson. The rest is the evidence trail that supports it.

Doing incident response or hardening right now? Jump straight to **Phase 9 (Detection Engineering)** and **Phase 10 (Mitigation)**.

Building your own research practice? Start with [`RRM.md`](./RRM.md), then [`methodology/`](./methodology/) — the standards documents are written to be reusable outside this specific organization.

---

## Scope & responsible research

This organization studies **architecture, not exploitation**. Every publication is sourced from public vendor advisories, official CVE records, and reputable security research — cited per [`methodology/evidence-policy.md`](./methodology/evidence-policy.md). Where exploitation mechanics are relevant to understanding root cause, they are described at the architectural level only.

This repository does not contain, and will not accept via contribution, weaponized proof-of-concept code, working exploit scripts, or step-by-step attack walkthroughs — see [`CONTRIBUTING.md`](./CONTRIBUTING.md) for the full standard.

---

## About

**Rich Security Research** is maintained by **Joel Lemos Peck'er** (**[@RichJJ98](https://github.com/RichJJ98)**) — Application Security (AppSec) and Vulnerability Researcher focused on root-cause analysis, architectural trust boundaries, and defensive detection engineering.

* **Portfolio & Research Hub:** [richjj98.github.io](https://richjj98.github.io/)
* **LinkedIn:** [Joel Lemos Peck'er](https://www.linkedin.com/in/joel-lemos-peck-er/)
* **Engineering & Tooling:** Nexora Labs ([Firmware Auditor](https://github.com/RichJJ98/firmware-auditor) · [AegisDrop](https://github.com/RichJJ98/aegisdrop))

**License:** all research, methodology documents, and templates in this repository are licensed under [CC BY 4.0](./LICENSE) — reuse and adaptation are welcome with attribution.
