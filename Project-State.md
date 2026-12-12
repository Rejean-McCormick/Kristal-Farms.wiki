# Project State

**Status:** Active research and development baseline  
**Evidence baseline:** 2026-08-31; **direction overlays:** 2026-10-12 and 2026-11-10  
**Public release:** `2026.08.30`  
**Canonical basis:** `docs/00-control/PROJECT_STATE.md`, `docs/00-control/WORKSTREAMS.md`, `RELEASE_MANIFEST.json`  
**Public limits:** not an engineering approval, environmental conclusion, community authorization, market forecast or investment decision

## Two dates that must not be collapsed

The current public release manifest remains **2026.08.30**. The controlled project state and newer workstreams have a **2026-08-31 working baseline**. This wiki uses the working baseline for current direction while preserving the release date where release artifacts still say `2026.08.30`.

## Core project thesis

Kristal Farms tests whether some remote renewable resources can be developed more effectively by bringing flexible compute to the energy and exporting digital value as portable Kristals or connected services rather than defaulting to long road and high-voltage export corridors.

> **new remote generation → protected community interface → flexible local compute → portable Kristals / connected services as required**

Community and critical loads have priority over interruptible compute. No active site is ranked or selected.

## Physical architecture

Three compute layouts remain valid:

1. generation-side;
2. community/port-side;
3. split/hybrid.

Selection depends on electrical distance, fibre, marine/ground logistics, maintenance, environment, security, heat value and host-community preference.

## Compute commercial model

Kristal Farms can provide serviced compute sites with power handoff, cooling interface, fibre handoff, shared physical security, metering/telemetry and logistics. Tenant hardware/control depends on the contract; the default security model is a tenant-controlled encrypted environment where Kristal Farms does not require routine access to private models, datasets, prompts, application content or decryption keys.

See [[Serviced Compute Pads]], [[Secure Compute and Black Box Tenancy]] and [[Responsible International Tenancy]].

## New workstreams

- **WS-15 — International tenancy & counterparty governance:** build a jurisdiction-aware tenant pipeline with eligibility records, due diligence, tenant requirements and contractual controls while preserving content-blind tenancy.
- **WS-16 — Mine infrastructure reuse & storage:** study underground/industrial reuse, surface brownfields and mine-pit pumped storage with unranked evidence and reuse-specific gates.
- **WS-17 — International mobilization & distributed resilience:** validate international demand, coordinate Canadian/telecom/marine enabling conditions and manage concentration risk without implying a defence alliance.

## International mobilization

The active strategic direction seeks to validate a 12-slot planning portfolio around:

- new renewable generation consumed locally;
- practical marine access;
- high-capacity standard telecom;
- comparatively low ecological sensitivity that still requires proof;
- diversified tenants, jurisdictions, carriers, ports and sites.

The next commercial gate is direct demand evidence, ideally including non-binding expressions of interest from multiple eligible organizations. A research candidate is not an interested or committed tenant.

## Mine reuse and storage

Mine assets are optional research inputs, not project prerequisites.

- Recent closed/suspended/care-and-maintenance underground mines may retain ramps, electrical systems, pumping, ventilation, communications or surface infrastructure worth evaluating.
- Open pits of any age may be screened as possible pumped-storage reservoirs if usable volume, head, geotechnics, hydrogeology, environment, rights/governance and system value support deeper study.
- Mine age is therefore context, not a universal exclusion rule.

No mine record establishes availability, safe occupancy, storage feasibility, current electrical capacity or project rights.

## Screening and evidence

Current screening remains:

- `screening_mode = unranked`;
- `ranking_allowed = false`.

The data model and application preserve provenance and explicit unknowns. A missing value is not silently replaced by a proxy.

## What is established

- controlled reference architecture and community-priority rule;
- PostGIS-oriented canonical data model and governed publication architecture;
- 24-river hydrology research set anchored to official WSC station references;
- repeatable geometry/hydrology workflows with review gates;
- structural economic comparison method for generic architecture stress tests;
- accepted content-blind and counterparty-screening ADRs;
- an implemented Observatory Northern Atlas and International 12 surface;
- mine-reuse screening semantics and exploratory inventory.

## What is not established

The repository does not yet establish:

- a preferred river, corridor or project site;
- authoritative connected river geometry for every research river;
- engineering intake/powerhouse alignments, project head, design flow or buildable MW;
- environmental acceptability or authorization;
- Indigenous/community authorization or benefit arrangements;
- exact fibre routes, capacity, redundancy or SLA;
- heavy-project-cargo capability at a specific port;
- final electrical design or vendor quotations;
- a committed international anchor tenant or offtake agreement;
- a mine approved or available for Kristal Farms reuse;
- an underground mine certified as safe or fit for occupied compute use;
- a mine-pit pumped-storage site with validated usable volume, head, water balance, geotechnics, environmental acceptability or system value;
- bankable CAPEX/OPEX, NPV or IRR.

## Open control issue

The project-control narrative treats responsible international tenancy as current policy, but the machine-readable **r2 jurisdiction schedule** still carries `PROPOSED_C0_ADOPTION`, and decision D-011 remains open. This wiki therefore distinguishes the accepted governance framework from the proposed r2 country-state overlay and does not present that overlay as finally adopted.


## Three workload profiles (direction overlays: 2026-10-12 and 2026-11-10)

| Profile | Workload | External delivery |
|---|---|---|
| [[Kristal Wink]] | Proposed single-turbine, wind-following interruptible AI cell | Opportunistic digital links or authenticated encrypted media |
| [[Autonomous Batch Farm]] | Proposed local training/fine-tuning, simulation and large batch jobs lasting days or weeks | Optional lightweight satellite supervision and deferred bulk delivery by road, air, sea or network |
| Connected Farm / serviced pads | Interactive, continuous or frequently synchronized workloads | Qualified fibre or other telecom meeting actual SLA |

External fibre is workload-dependent; fast **internal** GPU/storage networking may still be essential. Community and critical loads have priority; independent electrical/thermal safety and tenant confidentiality remain mandatory. Neither offline profile is an implemented service or a proven business case.

## Additional controls and unresolved evidence

The canonical `docs/00-control/PROJECT_STATE.md` distinguishes the October and November owner directions from the August evidence baseline. ADR-0024 and ADR-0025 remain proposed. No single-turbine site, safe tower integration, critical village autonomy, battery reserve, disconnected large-scale training feasibility, satellite coverage, secure shipment protocol, purchaser, price, profitability or adopted founders charter is established. Existing hydro atlas and fibre economics have not been recomputed for these profiles. See [[Gouvernance Collective et Assemblee des Fondateurs]] and [[Risks and Go No Go Gates]].
