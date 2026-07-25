# Understanding Why Secure Systems Fail
### A CVE research series by Rich Security Research (RichJJ98)

This repository is a growing collection of engineering-focused CVE case studies. Each paper treats a vulnerability as **evidence of an engineering decision**, not just a bug to describe. The goal is for each entry to remain useful years later — as a reference for *why* the failure happened and *how to avoid the same class of mistake* — not just as a historical record of one patched CVE.

Every paper follows the same fixed structure (the **Rich Research Methodology / RRM**), so once you've read one, you know how to navigate all of them:

1. Executive Summary
2. Understanding the Product
3. Architectural Context
4. Trust Boundary Analysis
5. Hidden Assumptions
6. Engineering Decision Analysis
7. Root Cause Analysis
8. Patch Analysis
9. Detection Engineering
10. Mitigation
11. Lessons for Engineers
12. Generalization (how this failure pattern shows up in other products)

**What this series intentionally avoids:** weaponized proof-of-concept code, step-by-step exploitation walkthroughs, and sensationalized framing. The subject is always the *architecture*, not the exploit.

---

## 📁 Repository structure

```
.
├── README.md                          ← this file (series index)
├── CVE-2026-27876-grafana/
│   └── CVE-2026-27876-grafana-sql-expressions-rce.md   ✅ published
├── CVE-2026-27880-grafana/
│   └── CVE-2026-27880-grafana-openfeature-dos.md       ✅ published
├── CVE-2026-23921-zabbix/
│   └── README.md                      ← placeholder, paper pending
├── CVE-2024-42327-zabbix/
│   └── README.md                      ← placeholder, paper pending
└── assets/
    └── diagrams/                      ← exported PNGs of mermaid diagrams (for non-GitHub readers)
```

> Note: the two Zabbix folders currently hold a placeholder `README.md` summarizing what's known so far. Replace each with the finalized RRM paper (`CVE-2026-23921-zabbix-api-sqli.md` and `CVE-2024-42327-zabbix-api-sqli.md` respectively) and delete the placeholder once ready.

Each CVE gets its own folder named `CVE-YYYY-NNNNN-<product>/`, containing:
- The main paper (`.md`)
- Any supporting diagrams exported as static images (so the content renders identically outside GitHub — e.g. when shared as PDF or read by tools that don't render Mermaid)

---

## 📚 Published case studies

| # | CVE | Product | CVSS | One-line takeaway |
|---|---|---|---|---|
| 001 | [CVE-2024-42327](./CVE-2024-42327-zabbix/) | Zabbix | 9.9 Critical | Insufficient permission checks on a `.get` API method allowed unauthenticated-adjacent privilege abuse *(placeholder — paper pending)* |
| 002 | [CVE-2026-23921](./CVE-2026-23921-zabbix/) | Zabbix | 8.7 High | Unsanitized `sortfield` parameter enabled blind, time-based SQLi in the API service layer *(placeholder — paper pending)* |
| 003 | [CVE-2026-27876](./CVE-2026-27876-grafana/CVE-2026-27876-grafana-sql-expressions-rce.md) | Grafana | 9.1 Critical | A SQL-compatibility feature's unscoped file-write capability broke an unrelated plugin's filesystem trust assumption, chaining into RCE |
| 004 | [CVE-2026-27880](./CVE-2026-27880-grafana/CVE-2026-27880-grafana-openfeature-dos.md) | Grafana | 7.5 High | A new, unauthenticated feature-flag endpoint shipped without input-size bounds, enabling pre-auth memory-exhaustion DoS |

---

## 🧭 How to read these papers

If you're short on time, read **Phase 1 (Executive Summary)**, **Phase 5 (Hidden Assumptions)**, and **Phase 12 (Generalization)** — those three sections carry the reusable engineering lesson. The rest is the evidence trail that supports it.

If you're doing incident response or hardening right now, jump straight to **Phase 9 (Detection Engineering)** and **Phase 10 (Mitigation)**.

---

## ⚖️ Scope & disclaimer

This series is for educational and defensive purposes. All technical claims are sourced from public vendor advisories, CVE records, and reputable security research publications — each paper cites its sources. No content here is intended to provide meaningful uplift toward exploiting unpatched systems; where relevant, exploitation mechanics are described at the architectural level only.

---

## 🔗 Connect

- GitHub: [@RichJJ98](https://github.com/RichJJ98)
- edX: JoelPecker

*New case studies are added as critical CVEs are responsibly disclosed and analyzed. Star ⭐ the repo to follow along.*
