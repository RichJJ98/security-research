# Roadmap

This tracks the direction of Rich Security Research, not just a task list. It's split into what's published, what's in progress, and what the collection is working toward structurally.

## Published

| CVE | Product | CVSS | Status |
|---|---|---|---|
| CVE-2026-27876 | Grafana | 9.1 Critical | ✅ Published |
| CVE-2026-27880 | Grafana | 7.5 High | ✅ Published |

## In progress

| CVE | Product | CVSS | Status |
|---|---|---|---|
| CVE-2026-23921 | Zabbix | 8.7 High | 🔶 Research notes gathered, paper pending |
| CVE-2024-42327 | Zabbix | 9.9 Critical | 🔶 Source material available (Harvard capstone project), needs reformatting into RRM structure |

## Candidate research (not yet started)

Vulnerabilities under consideration for future case studies, evaluated primarily on **how generalizable the underlying engineering lesson is** — not just severity score:

- CVE-2026-42129 (Grafana — Loki datasource plugin path traversal / sandbox escape)
- Additional Zabbix CVEs from the 2025–2026 disclosure set, if they demonstrate a distinct failure pattern from CVE-2026-23921 rather than a repeat of the same lesson

## Structural / methodology roadmap

- [x] Define the 12-phase Rich Research Methodology ([`RRM.md`](./RRM.md))
- [x] Establish evidence policy and source-authority hierarchy ([`methodology/evidence-policy.md`](./methodology/evidence-policy.md))
- [x] Establish diagramming standard (Mermaid default, `.drawio` for exceptions) ([`methodology/diagrams.md`](./methodology/diagrams.md))
- [x] Publish contribution guidelines ([`CONTRIBUTING.md`](./CONTRIBUTING.md))
- [ ] Populate `assets/diagrams/` with exported static images for each publication's Mermaid diagrams, so content renders identically off-GitHub (e.g., shared as PDF)
- [ ] Add a per-publication "evidence trail" appendix experiment — a machine-readable citation list (claim → source URL) alongside the prose, to make the evidence policy independently auditable per paper
- [ ] Cross-reference index: a single page mapping *engineering failure patterns* (not CVEs) to every publication that touches them, so a reader interested in "trust-boundary composition failures" specifically can find every relevant case study without reading the whole collection
- [ ] Establish a lightweight external review step (a second set of eyes before publication) once the collection has more than one contributor

## Cadence

This collection prioritizes depth and methodology consistency over publication volume. The target is a small number of thoroughly-researched case studies per quarter, published quickly after responsible disclosure when possible (the highest-leverage publication window is the first 1–2 weeks after a CVE goes public), rather than a high volume of shallow summaries.
