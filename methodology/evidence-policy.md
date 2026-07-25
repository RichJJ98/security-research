# Evidence Policy

This document governs how sources are used, weighted, and cited across every publication in this organization.

## The standing test

Every technical statement in a publication must be able to answer, on demand:

- How do we know this?
- Which source proves this — vendor advisory, official commit, official documentation, or CVE record?
- If no source proves this, is it clearly labeled as speculation?

If a claim cannot pass this test, it does not go in the publication. Plausible-sounding narrative is not a substitute for a citation.

## Source hierarchy

When sources disagree, this is the order of authority used to resolve the conflict:

1. **Primary vendor disclosure** (official security advisory, blog post, changelog, commit) — highest authority. Timelines, affected versions, and official mitigation guidance are taken from here whenever available.
2. **Official CVE record** (MITRE / NVD) — authoritative for CVE ID, CVSS vector as officially scored, and CWE where the vendor or CNA has explicitly assigned one.
3. **Established third-party security research** (named researchers, established vulnerability research teams, reputable vendor security blogs with a named author) — used to fill gaps the primary source doesn't cover, always attributed.
4. **Aggregator / enrichment databases** (including AI-generated CVE summaries) — treated as the *lowest* authority. Useful for surfacing a lead or a detail worth verifying, never cited as the sole source for a load-bearing technical claim.

## Handling disagreement between sources

When a lower-authority source contradicts a higher-authority one — or contradicts its own stated mechanism — **the publication says so explicitly, in the text, rather than silently picking one.**

**Worked example:** [`research/CVE-2026-27880-grafana/`](../research/CVE-2026-27880-grafana/), Phase 7, documents a case where a third-party aggregator classified the vulnerability as CWE-787 (Out-of-bounds Write) while describing a mechanism (unbounded memory allocation from unvalidated input) that does not match that CWE's definition. The publication does not adopt the aggregator's classification, and explains why in the text. This is the standard, not the exception — publications are expected to actively check whether a source's classification matches its own stated mechanism, not just copy the label forward.

## Speculation labeling

Where a publication reasons about *why* an engineering decision was made — motive, trade-off, or internal team dynamics — and no source directly confirms it, the text must mark this explicitly (e.g., "plausibly," "the available evidence suggests, without direct confirmation," "this is inference from the incident timeline, not a stated vendor rationale"). Phase 6 (Engineering Decision Analysis) is the phase most at risk of unlabeled speculation, since it asks *why* a team built something the way they did — a question primary sources rarely answer directly.

## What this policy does not permit

- Treating a CVSS score, affected-version range, or timeline from a secondary source as authoritative when the primary vendor disclosure states something different.
- Presenting AI-generated vulnerability-database prose as though it were vendor-confirmed technical detail.
- Filling a gap in available evidence with a specific, uncited technical claim (e.g., naming a function, file path, or exact payload shape) that no cited source actually states — see the [publication scope note](../README.md#scope--responsible-research) on avoiding exploitation-enabling detail.
