# Energy Hosting Architecture

**Status:** Current reference architecture  
**Evidence baseline:** 2026-08-31; **direction overlays:** 2026-10-12 and 2026-11-10  
**Canonical basis:** project state and international mobilization strategy  
**Public limits:** project-specific resource, interconnection and regulatory treatment remain unresolved

## Primary rule

Kristal Farms does not begin by asking how many “spare MW” a community grid has. It asks whether **new renewable generation** can support protected community value and flexible local compute.

> **new generation → protected community interface → flexible compute → portable Kristals / connected services as required**

## Mandatory design rules

1. Community and critical loads are priority loads.
2. Compute is flexible/curtailable before essential community service.
3. New generation and compute scale together.
4. Generation-side, community/port-side and hybrid layouts remain valid.
5. Heat recovery is optional and justified only where useful sinks and economics support it.
6. Short local/MV electrical links are acceptable where required; the target is avoided/reduced long HV export burden.
7. Fibre route, capacity, redundancy, SLA and repair assumptions must be evidenced before a site claim.
8. External renewable projects are references, not Kristal Farms candidates.
9. No site ranking is active.
10. Regulatory applicability must be determined for each ownership/interconnection architecture.

## International site doctrine

For the new international workstream, the preferred commercial thesis is **new renewable generation consumed locally**. Existing power may support construction where appropriate and authorized, but existing dams/community systems are not the assumed long-term compute supply.

Practical marine access and standard high-capacity telecom are part of the site architecture, not afterthoughts.

## Telecom boundary

Kristal Farms defines required service characteristics; carriers use standard telecom technologies. The architecture does not require a proprietary Kristal data protocol or mandatory shared data network among tenants.


## Three workload profiles (direction overlays: 2026-10-12 and 2026-11-10)

| Profile | Workload | External delivery |
|---|---|---|
| [[Kristal Wink]] | Proposed single-turbine, wind-following interruptible AI cell | Opportunistic digital links or authenticated encrypted media |
| [[Autonomous Batch Farm]] | Proposed local training/fine-tuning, simulation and large batch jobs lasting days or weeks | Optional lightweight satellite supervision and deferred bulk delivery by road, air, sea or network |
| Connected Farm / serviced pads | Interactive, continuous or frequently synchronized workloads | Qualified fibre or other telecom meeting actual SLA |

External fibre is workload-dependent; fast **internal** GPU/storage networking may still be essential. Community and critical loads have priority; independent electrical/thermal safety and tenant confidentiality remain mandatory. Neither offline profile is an implemented service or a proven business case.
