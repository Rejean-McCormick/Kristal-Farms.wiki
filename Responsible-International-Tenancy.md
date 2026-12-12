# Responsible International Tenancy

**Status:** Governance framework current; r2 jurisdiction schedule proposed pending explicit C0 adoption  
**As of:** 2026-08-31  
**Canonical basis:** `docs/00-control/INTERNATIONAL_TENANT_GOVERNANCE.md`, ADR-0021, ADR-0022, `contracts/policy/international-tenant-governance.yaml`, `contracts/policy/jurisdiction-eligibility.yaml`  
**Public limits:** project policy is not legal advice, a sanctions determination or a judgment about populations

Kristal Farms intends to serve international compute demand while retaining the right to decline commercial relationships that do not meet project governance, risk or long-term legitimacy requirements.

The governing sequence is:

> **jurisdictional eligibility → counterparty due diligence → contractual eligibility → black-box tenancy**

The policy governs **who receives access to project infrastructure**. It does not make routine access to private encrypted compute content a condition of tenancy.

## Eligibility states

| State | Meaning | Contracting posture |
|---|---|---|
| `ELIGIBLE` | No identified policy-level barrier after proportionate review. | Normal commercial diligence may proceed. |
| `ENHANCED_DUE_DILIGENCE` | Material uncertainty, complex ownership/control, elevated jurisdictional risk or sensitive institutional role. | No binding tenancy until deeper review closes. |
| `SUSPENDED` | Eligibility cannot presently be determined or external events require a hold. | New contracting/expansion paused. |
| `INELIGIBLE` | Counterparty/control relationship conflicts with an explicit exclusion or unacceptable risk threshold. | No tenancy/offtake/operator agreement. |

A state applies to a **specific legal counterparty and control structure at a point in time**. It must not be generalized to individuals based on nationality, ethnicity, religion or other protected characteristics.

## Due diligence before access

A proportionate file should establish:

- legal name, registration and principal place of business;
- ultimate beneficial ownership and effective control;
- relevant parent/subsidiary/affiliate relationships;
- sanctions/restricted-party screening under applicable Canadian law;
- export-control/trade implications when applicable;
- source of funds/financing where material;
- relevant externally verifiable enforcement, fraud, corruption, human-rights or cyber-abuse findings;
- undisclosed government/military/intelligence or prohibited-party relationships where relevant;
- reseller/subtenant structure and pass-through controls;
- a high-level workload class sufficient for safety, power, cooling, networking and legal classification **without requiring disclosure of private models, datasets, prompts or content**.

## Sensitive institutional roles

The controlled policy places a higher review bar on categories such as military/defence entities, intelligence/state-security bodies, population-scale biometric-surveillance providers, high-risk dual-use technology providers and reseller/subtenant aggregators.

The decision concerns the counterparty, ownership/control and externally verifiable institutional role — not inspection of encrypted workload content.

## Proposed r2 jurisdiction overlay

The machine-readable r2 schedule currently describes a set of `INELIGIBLE` and `SUSPENDED` jurisdictions and defaults non-listed jurisdictions to `ENHANCED_DUE_DILIGENCE`.

However, both policy contracts label the r2 schedule **`PROPOSED_C0_ADOPTION`**, and decision D-011 remains unresolved. Therefore:

- this wiki does **not** treat the r2 country list as finally adopted;
- a future public list must follow the canonical decision record;
- a country-level state is a project counterparty-risk control, not a claim about every organization or person in that jurisdiction;
- counterparty eligibility does **not** imply a technology-origin embargo.

## Contractual enforcement without content inspection

Tenant agreements should rely on representations, warranties, covenants, change-of-control notices, pass-through reseller controls and suspension/termination rights.

The project must not defeat encryption to search for possible violations.

## Review triggers

Re-review, suspension or termination may be triggered by evidence such as:

- sanctions designation or binding legal prohibition;
- material beneficial-ownership/control change;
- substantiated sanctions evasion or prohibited-party concealment;
- material eligibility fraud/misrepresentation;
- serious externally verifiable policy conflict;
- shared-infrastructure abuse;
- legal inability to continue service.

## Records and privacy boundary

Eligibility records should capture decision state/date, counterparty/control snapshot, sources, approver, unresolved issues and next review trigger. These are restricted governance records. Public outputs should expose only the policy/status information approved for publication.

See [[Secure Compute and Black Box Tenancy]], [[International Mobilization and Distributed Resilience]] and [[International Portfolio Research]].
