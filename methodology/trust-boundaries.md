# Trust Boundary Analysis Standard

This document defines how Phase 4 (Trust Boundary Analysis) of every [RRM](../RRM.md)-driven publication is built.

## Purpose

Nearly every vulnerability this organization studies is, at its core, a **trust boundary that moved without anyone updating the code that depended on where it used to be.** Phase 4 exists to make that boundary explicit before Phase 5 explains why it moved.

## The standard table

Every publication includes a trust boundary table with, at minimum, these columns:

| Element | Classification | Notes |
|---|---|---|

Where **Classification** is one of:

- **Fully untrusted / unauthenticated** — reachable by anyone, no credential required.
- **Untrusted (low-privilege, but authenticated)** — reachable by any authenticated identity, regardless of role.
- **External input** — data supplied by a caller, regardless of their trust tier.
- **Trusted component (correctly)** — a component whose trust is scoped accurately to its actual capability.
- **Trusted component (incorrectly)** — a component treated as safe that, on inspection, has a broader capability than its trust tier accounts for. *This classification is the one that usually points directly at the root cause.*
- **Implicitly trusted** — trust that exists only because of an environmental assumption (e.g., "only an admin action could have produced this file"), not because of an enforced check.

## The two standing questions

Every trust boundary section must explicitly answer:

1. **Where does trust begin?** — i.e., where was the boundary *intended* to be, by the people who designed the component in isolation.
2. **Where does trust actually end?** — i.e., where the boundary *actually* holds once every component that shares state, filesystem access, memory, or a network path with the vulnerable flow is accounted for.

The gap between those two answers is, in nearly every case studied in this collection, exactly where Phase 5 (Hidden Assumptions) picks up.

## Common failure shapes to check for

- A boundary enforced by **role-based access control** that has no bearing on a **capability** reachable through an unrelated feature (see `research/CVE-2026-27876-grafana/`).
- A boundary that exists only because, historically, no other code path could reach a given resource — and silently stops existing the moment a new feature changes that (same case study, Phase 5).
- A boundary that was never established at all because the component was assumed to be low-stakes by nature, rather than by enforced constraint (see `research/CVE-2026-27880-grafana/`, where an unauthenticated endpoint was justified by data sensitivity, not by an availability-focused trust assessment).
