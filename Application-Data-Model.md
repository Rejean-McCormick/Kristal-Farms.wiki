# Application Data Model

**Status:** Current application/data architecture  
**As of:** 2026-08-31  
**Canonical basis:** application architecture, policy contracts and publishing pipelines  
**Public limits:** publication artifacts are derived views, not the canonical source of truth

Kristal Farms uses an application-native geospatial/evidence model rather than treating standalone map layers as the system of record.

## Operational source of truth

The target operational source of truth is **PostgreSQL + PostGIS**. GeoJSON, MVT, PMTiles, COG, GeoPackage and JSON publications are derived for web, analysis or exchange.

## Core separation

The model distinguishes:

- `PLACE`, `ASSET`, `PROJECT`, `CORRIDOR`, `NATURAL_FEATURE`;
- `SOURCE`, `EVIDENCE`, `OBSERVATION`;
- `SCENARIO`, `ASSUMPTION`, `RESULT`;
- system configuration, ingestion jobs and releases.

A valid evidence record may have `geometry = NULL`. Missing geometry is not repaired with invented coordinates.

## Governance additions

International tenancy adds two data classes that must remain separate:

1. **restricted eligibility/due-diligence records** — legal counterparty, ownership/control, screening evidence, reviewers and decision state;
2. **public derived portfolio artifacts** — only fields approved for public research presentation.

The machine-readable jurisdiction/policy contracts are governance inputs, not map decorations.

## International portfolio

`research/commercial/international_portfolio_12.yaml` is a research source. `data/publish/current/international_portfolio_public.json` is a derived working public artifact consumed by the app.

The current canonical public release manifest has not yet been reconciled to declare that artifact, so publication status should remain explicit.

## Mine research

Mine-reuse fields can live in research metadata while the workstream is exploratory. If they become routinely queried/published, they should be promoted through governed migrations/contracts/tests rather than left only in free-form JSON.

## Required semantics

The data model preserves distinctions such as:

- planning margin ≠ validated compute capacity;
- reference project ≠ Kristal Farms candidate;
- observation ≠ assumption;
- terrain drop ≠ project head;
- historical mine power ≠ current capacity;
- mine depth ≠ storage head;
- pit volume ≠ usable cycled volume;
- prospect ≠ committed tenant;
- evidence completeness ≠ ranking.

See [[Research Layers and Map Data]] and [[Public Repository and Confidence Levels]].

## Proposed offline workload boundary

Candidate signed/versioned job manifests, provenance, checkpoints and verified delivery inventories remain research specifications under ADR-0025; no Kristal v10 protocol, new schema or release is claimed. Private tenant datasets and outputs do not become public artifacts by default.
