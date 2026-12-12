# Secure Compute and Black-Box Tenancy

**Status:** Current confidentiality/security model  
**As of:** 2026-08-31  
**Canonical basis:** `docs/security/TENANT_CONFIDENTIALITY_BOUNDARY.md`, ADR-0021, ADR-0022, `docs/00-control/INTERNATIONAL_TENANT_GOVERNANCE.md`  
**Public limits:** “black box” means content-blind routine operations, not absence of law, safety controls or infrastructure telemetry

> **Select counterparties; do not inspect private compute.**

Kristal Farms separates **commercial admission and shared physical operations** from **tenant private digital systems**.

## Admission comes first

International access is not automatic. Before a tenancy, anchor-offtake or tenant-operator relationship, the project uses a sequence of:

1. jurisdictional eligibility;
2. legal-counterparty identification;
3. beneficial ownership and effective-control review;
4. sanctions/restricted-party screening and export/trade review where applicable;
5. proportionate responsible-business due diligence;
6. contractual eligibility and pass-through controls for resellers/subtenants;
7. periodic re-review when control or external evidence changes.

Eligibility uses categorical states: `ELIGIBLE`, `ENHANCED_DUE_DILIGENCE`, `SUSPENDED`, `INELIGIBLE`.

The accepted governance framework is current; the machine-readable r2 jurisdiction overlay still identifies itself as `PROPOSED_C0_ADOPTION` and should be described as proposed until the open C0 decision is resolved.

## Kristal Farms-controlled plane

Depending on the service contract, Kristal Farms may operate:

- electrical service, metering and curtailment interface;
- cooling/service-water interfaces;
- fibre handoff and shared network transport;
- facility/perimeter security and physical access coordination;
- environmental, power and facility telemetry;
- shared-infrastructure maintenance and incident response;
- billing/SLA records.

Content blindness is **not** operational blindness.

## Tenant-controlled plane

Unless a separately scoped managed service says otherwise, the tenant controls its:

- server/accelerator configuration and private network;
- operating systems/hypervisors;
- models and model weights;
- datasets and databases;
- prompts, payloads and outputs;
- application identities/authorization;
- encryption keys and secrets;
- internal application logs and private workload telemetry.

The tenant may own/control hardware and modules, or use logically dedicated systems, according to contract. The wiki does not promise the same custody model for every tenancy.

## Normal operations must not require

- disclosure or escrow of tenant decryption keys;
- routine plaintext application access;
- routine inspection of models, datasets, prompts, files or outputs;
- covert content-monitoring;
- a standing decryption backdoor;
- private-content inspection as the mechanism for enforcing counterparty policy.

Managed services that require logical access must be separately contracted and scoped.

## What remains observable

Kristal Farms may process minimum necessary service telemetry such as:

- power draw, quality and curtailment state;
- cooling demand, flow/pressure and environmental alarms;
- physical-entry/security events;
- network availability, aggregate use, routing/fault data and shared-infrastructure security signals;
- maintenance, billing and SLA records.

Telemetry should be purpose-limited and access-controlled.

## Law, safety and physical access

Black-box tenancy does not remove:

- Canadian sanctions, trade/export-control or other legal obligations;
- valid legal process;
- life-safety, fire, electrical-isolation or facility-protection access;
- the tenant’s responsibility for its own systems, credentials and keys.

A valid legal request should be scoped to information Kristal Farms actually possesses or controls. The project should not create a persistent decryption capability merely to make future access easier.

## Resellers and layered tenancy

A reseller or subtenant cannot be used to bypass the eligibility boundary. Where capacity is resold, downstream counterparties inherit the policy. A global pooled service that may serve ineligible customers requires a dedicated eligibility-bounded allocation mechanism or another verifiable separation.

Audit rights concern eligibility process/allocation records, not private workload content.

## Public wording

Preferred concise description:

> **Kristal Farms operates the infrastructure. The tenant controls the compute.**

Preferred expanded description:

> Tenant environments are designed to remain encrypted and content-blind to routine Kristal Farms operations. Kristal Farms governs access through counterparty due diligence and contract, not by inspecting private models, datasets or application content.

See [[Responsible International Tenancy]] and [[Serviced Compute Pads]].

## Proposed deferred delivery boundary

For [[Autonomous Batch Farm]], tenants retain control of private models, data, keys and application logs. Contracts must allocate media custody, loss, incident handling, delivery and output ownership. No routine plaintext inspection is introduced; independent local safety cannot depend on external connectivity.
