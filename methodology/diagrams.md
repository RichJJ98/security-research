# Diagramming Standard

This document governs how diagrams are produced across every publication, referenced from [`RRM.md`](../RRM.md) Phase 3 and Phase 7.

## Default toolchain: Mermaid

Every publication uses **Mermaid** diagrams embedded directly in the Markdown file as the default format, because:

- They render natively on GitHub with no external viewer required.
- They stay version-controlled as plain text — diffable, reviewable, and mergeable like code.
- They don't require an external tool to update when a paper is revised.

Standard Mermaid diagram types used in this collection:

| Phase | Typical diagram type | Purpose |
|---|---|---|
| Phase 3 — Architectural Context | `flowchart` | Components and data flow, scoped to the vulnerable capability |
| Phase 4 — Trust Boundary Analysis | `flowchart` (with trust-tier subgraphs) or table only | Visualizing where boundaries were intended vs. where they actually held |
| Phase 7 — Root Cause Analysis | `sequenceDiagram` | Step-by-step request/data/identity flow through the vulnerable path |
| Phase 8 — Patch Analysis | `flowchart` (before/after pair) or table | Contrasting pre-patch and post-patch trust/data flow |

## When to use `templates/*.drawio` instead

The [`templates/`](../templates/) directory also provides `.drawio` starting points for cases where a diagram genuinely needs free-form layout Mermaid can't express well — e.g., a dense multi-tenant architecture diagram, or a diagram intended for reuse in a slide deck or PDF export outside GitHub. These are the exception, not the default. If you reach for a `.drawio` file, export a static PNG/SVG into the publication's `assets/` subfolder as well, so the diagram still renders for readers outside draw.io.

## Rules that apply regardless of tool

- **No diagram is only a screenshot of vendor documentation.** Diagrams are original, redrawn to isolate exactly the components relevant to the CVE under discussion.
- **Every diagram earns its place.** A diagram that repeats what the paragraph above it already said in words is not helping the reader — a diagram is included when it makes a relationship (data flow, trust tier, sequence/timing) faster to understand than prose alone.
- **Label trust tiers explicitly.** Any diagram touching Phase 4 content should visually distinguish untrusted/external elements from trusted/internal ones (e.g., separate subgraphs, consistent color/labeling conventions), not just list them in a table elsewhere.
- **Diagrams never include exploitation-enabling specificity** — exact payload strings, working exploit code, or step-by-step attack scripting. A sequence diagram may show *that* a malicious file write occurs and *that* it's later loaded by a trusted component; it does not show the specific bytes or function calls that would let a reader reproduce the exploit unassisted. See the [evidence policy](./evidence-policy.md) and the [publication scope note](../README.md#scope--responsible-research).
