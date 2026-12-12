# Explorer and Showcase

**Status:** Observatory application in active development  
**As of:** 2026-08-31  
**Canonical basis:** `apps/web/components/shell/KristalFarmsObservatoryShell.tsx`, International 12 component and current interface tests  
**Public limits:** workspace presence does not imply full product completion

The current application is organized as a single **Kristal Farms Observatory** shell with five governed workspaces.

## 01 — Northern Atlas

**Implementation:** dedicated component implemented.

Purpose:

- evidence-first geographic exploration;
- governed published extent;
- hydrology/community/infrastructure context;
- evidence inspection without manufacturing missing geometry;
- unranked visual semantics.

## 02 — Corridors

**Implementation:** scaffold / governed product framing.

Purpose:

- turn broad research into decision-grade corridor dossiers;
- preserve required hydro, fibre, marine, community/rights and environmental gates;
- remain unranked until controlled evidence supports comparison.

The workspace exists in the shell, but it is not yet a completed dossier product.

## 03 — International 12

**Implementation:** dedicated portfolio explorer implemented and tested.

Purpose:

- expose the 12-slot research portfolio;
- show service hypotheses, jurisdiction-policy context and outreach/diligence state;
- make `RESEARCH_ONLY` and `commitments_claimed=false` visible;
- avoid turning a prospect inventory into a commitment announcement.

See [[International Portfolio Research]].

## 04 — Economics

**Implementation:** scaffold / scenario framing.

Purpose:

- compare equal-scope architectures;
- expose sensitivities and unpriced components;
- avoid turning benchmark ratios into site CAPEX, NPV or IRR.

## 05 — Evidence

**Implementation:** scaffold / provenance framing.

Purpose:

- make source, evidence, assumptions, unknowns and publication controls inspectable;
- support provenance and release discipline.

## Relationship to older “Showcase / Explorer / Scenario Studio” language

The `2026.08.30` root release manifest still lists **Showcase**, **Explorer** and **Scenario Studio**. The current code has evolved into the five-workspace Observatory shell above. This wiki describes the code that exists while preserving the older release-manifest language as a release-state distinction.

## Visual discipline

Symbology and interface ordering communicate object type, validation state, role and temporal status — **not merit**. While `ranking_allowed=false`, the UI must not manufacture a site ranking through marker size, traffic-light colours, stars or ordered “best” lists.

## Implementation rule

Use three labels consistently:

- **implemented** — dedicated working component/behavior exists in current code/tests;
- **scaffold** — shell/workspace framing exists but the domain product is not complete;
- **target** — intended future behavior documented but not yet implemented.

This prevents the wiki from announcing five finished products simply because five navigation entries exist.
