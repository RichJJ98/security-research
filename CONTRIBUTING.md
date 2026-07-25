# Contributing to Rich Security Research

Thanks for your interest in this collection. This document explains how to propose a new case study, correct an existing one, or extend the methodology itself.

## Before you start

Read [`RRM.md`](./RRM.md) in full. Every publication here follows that methodology's 12-phase structure — a contribution that doesn't follow it will be asked to be restructured before review. Also skim one or two existing publications under [`research/`](./research/) to see the standard in practice.

## Ways to contribute

### 1. Propose a new case study
Open an issue with:
- The CVE ID and a one-sentence description of the failure pattern
- Why it's a good fit for this collection (i.e., does it teach a generalizable engineering lesson, or is it a narrow implementation bug?)
- Links to the primary vendor disclosure

If accepted, start from [`templates/vulnerability-template.md`](./templates/vulnerability-template.md) and place the finished paper under `research/CVE-YYYY-NNNNN-<product>/`.

### 2. Correct or improve an existing publication
Factual corrections, sourcing improvements, and clarity edits are always welcome via pull request. If you're disputing a technical claim, please include the source that supports your correction — per the [evidence policy](./methodology/evidence-policy.md), every claim needs one.

### 3. Extend the methodology
Proposals to refine the RRM itself, add a new methodology document under [`methodology/`](./methodology/), or improve the templates are welcome as issues for discussion before a pull request — methodology changes affect every future publication, so they get discussed first.

## Standards every contribution must meet

- **All 12 RRM phases present**, even if a phase is necessarily short for a given CVE (e.g., a vulnerability with no meaningful detection signal should still have a Phase 9 that says so, rather than omitting the section).
- **Every technical claim is sourced**, per [`methodology/evidence-policy.md`](./methodology/evidence-policy.md). Primary vendor disclosures take priority over aggregators.
- **No exploitation-enabling content.** This collection explains *why* a system failed architecturally — it does not publish working exploit code, weaponized payloads, or step-by-step attack scripts. See the scope note in [`README.md`](./README.md#scope--responsible-research). Pull requests containing this kind of content will not be merged.
- **At least one original diagram** for any publication with a non-trivial architecture or request flow, per [`methodology/diagrams.md`](./methodology/diagrams.md).
- **Vendor-neutral tone.** Publications analyze engineering decisions, not vendors' competence or reputation. Criticism is aimed at decisions and assumptions, never at individuals or organizations.

## Review process

Pull requests are reviewed against the checklist above before anything else — structural and sourcing issues are raised first, then technical accuracy, then prose. Expect at least one round of feedback even for well-researched submissions; that's normal for this collection, not a sign something is wrong.

## Code of conduct

Be precise, be evidence-based, and assume good faith. Disagreements about technical interpretation are welcome and expected — this is research, not marketing.
