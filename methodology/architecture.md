# Architecture Analysis Standard

This document defines how Phase 3 (Architectural Context) of every [RRM](../RRM.md)-driven publication is built.

## Purpose

Before a vulnerability can be understood, the *system* has to be understood. Phase 3 exists to answer a narrow, specific question: **what does this product actually look like, mechanically, before we talk about what went wrong with it?**

A reader should be able to skip straight from Phase 2 (Understanding the Product) to Phase 3 and come away knowing the pieces well enough to predict, on their own, where a trust boundary is likely to be misplaced — before Phase 4 tells them.

## What to include

For every publication, the architecture section should identify and diagram:

- **Entry points** — every way an external actor (authenticated or not) can send input into the system relevant to the CVE.
- **Services / processes** — the discrete runtime components involved (backend server, embedded engines, plugins, sidecars).
- **Data stores** — databases, filesystems, caches, or any persistent/semi-persistent shared state touched by the vulnerable flow.
- **Identity & authorization layer** — where and how the system decides who a caller is and what they're allowed to do.
- **Internal communication** — how components talk to each other (in-process calls, RPC, shared filesystem, message queues).
- **External integrations** — third-party services, plugins, or cloud provider APIs the vulnerable flow touches.

## Diagramming rule

**Never depend only on prose or screenshots to describe architecture.** Every publication includes at least one original diagram (Mermaid `flowchart` is the default for this collection — see [`diagrams.md`](./diagrams.md)) showing the components above and the direction of data flow between them, scoped specifically to the vulnerable capability — not a full product architecture diagram copied from vendor documentation.

## Worked reference

See [`research/CVE-2026-27876-grafana/`](../research/CVE-2026-27876-grafana/) Phase 3 for a full worked example: it isolates exactly the components relevant to the SQL Expressions → Sqlyze/AWS data source chain, and deliberately omits unrelated Grafana subsystems (alerting, dashboard storage) that don't participate in that specific vulnerability.
