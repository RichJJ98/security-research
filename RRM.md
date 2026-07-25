# The Rich Research Methodology (RRM)

> *"The vulnerability itself is only the evidence. The real subject is the engineering decision that allowed it to exist."*

This document defines the methodology used across every publication in this organization's [research](./research/) directory. It is the single source of truth for *how* we analyze a CVE. If you've read one paper in this collection, this document explains why every other paper looks the same way.

---

## Research Philosophy

The objective of this research is **not** to explain what a vulnerability is. Advisories, CVE records, and vendor blog posts already do that well. The objective is to explain **why secure software failed** — treating every CVE as an engineering case study in which the vulnerability is evidence, not the subject.

Research under this methodology prioritizes understanding over exploitation:

- Never focus on proof-of-concept reproduction first.
- Never prioritize exploit weaponization over architectural analysis.
- Always answer:
  - Why was the system designed this way?
  - Which trust assumption failed?
  - What engineering decision enabled the vulnerability?
  - Why does the patch actually work?
  - How can engineers prevent similar mistakes?

Every conclusion must be backed by evidence. Speculation is permitted only when clearly labeled as such — see [`methodology/evidence-policy.md`](./methodology/evidence-policy.md).

---

## Writing Standard

Publications in this collection are written to the standard of:

- Google Project Zero
- Trail of Bits
- Microsoft Security Research
- NCC Group
- Mandiant
- Unit 42

That means: professional, technical, educational, vendor-neutral, evidence-based — clear enough for students, deep enough for senior engineers. Never sensational. Teach first, then analyze.

---

## The 12 Phases

Every publication follows exactly this structure.

### Phase 1 — Executive Summary
What happened, why it matters, business impact, technical impact, and why engineers should care.

### Phase 2 — Understanding the Product
Product purpose, architecture overview, main components, deployment model, authentication/identity model, data flow. Answers: *why does this software exist?*

### Phase 3 — Architectural Context
The system's architecture, drawn and explained: APIs, services, authentication, authorization, database, internal communication, external integrations. See [`methodology/architecture.md`](./methodology/architecture.md).

### Phase 4 — Trust Boundary Analysis
Identifies trusted vs. untrusted components, external inputs, internal identifiers, authentication/authorization boundaries, data ownership, and trust assumptions. Answers: *where does trust begin, and where does it end?* See [`methodology/trust-boundaries.md`](./methodology/trust-boundaries.md).

### Phase 5 — Hidden Assumptions
The signature section of this methodology. Identifies the specific assumptions developers implicitly trusted, why each assumption seemed reasonable at the time, and why it failed.

### Phase 6 — Engineering Decision Analysis
Which design decision introduced the vulnerability, and why. Was code reused? Was convenience prioritized over strict validation? Was compatibility or performance prioritized? Could another design have prevented the issue?

### Phase 7 — Root Cause Analysis
The vulnerable logic, execution flow, data flow, identity flow, and (where applicable) memory/request flow — illustrated with diagrams, never skipped.

### Phase 8 — Patch Analysis
Not just *what* changed, but *why*. What assumptions disappeared? What validations were introduced? Does the patch fix implementation, design, or architecture? What was the security intent behind each modification?

### Phase 9 — Detection Engineering
Detection logic, logs, indicators, telemetry. Sigma/Suricata/YARA/Falco sketches where applicable. MITRE ATT&CK mapping. IOC discussion and threat-hunting starting points.

### Phase 10 — Mitigation
Separated into Immediate, Operational, Architectural, and Long-term, with explicit discussion of defense-in-depth.

### Phase 11 — Lessons for Engineers
Never "Lessons Learned." Always forward-looking: which engineering principles failed, how similar vulnerabilities can be prevented, how secure architectures should be designed.

### Phase 12 — Generalization
How this exact class of vulnerability could appear in other products — Grafana, Zabbix, Jenkins, GitLab, Gitea, Harbor, Vault, Kubernetes, cloud applications, identity providers, and beyond. The engineering mistake, generalized.

---

## Visual Standards

Every publication contains original diagrams — never screenshots alone. Minimum expected diagram types, where relevant to the CVE:

- Architecture
- Trust boundaries
- Authentication / attack flow
- Identity flow
- Before vs. after patch
- Sequence diagrams

See [`methodology/diagrams.md`](./methodology/diagrams.md) for the diagramming standard and [`templates/`](./templates/) for starting points.

---

## Research Quality Control

Every technical statement in a publication must be able to answer: *how do we know this?* — which source, which commit, which code, which documentation proves this. If evidence does not exist, the publication says so explicitly rather than filling the gap with plausible-sounding narrative. Full policy: [`methodology/evidence-policy.md`](./methodology/evidence-policy.md).

---

## Writing Goal

A publication under this methodology is not meant to become "another GitHub repository" summarizing a CVE. It is meant to be the reference engineers, researchers, students, and defenders cite when they search for that vulnerability — valuable years later because it teaches engineering principles, not because it documents a patch date.

---

## Author Identity & Series

**Organization:** Rich Security Research
**Series:** *Understanding Why Secure Systems Fail*

Every publication should feel like part of one consistent research collection. Readers should be able to recognize the methodology before they recognize the author — the methodology itself is part of the organization's reputation. Every publication optimizes for long-term educational value, technical depth, architectural clarity, and research credibility over speed or volume.
