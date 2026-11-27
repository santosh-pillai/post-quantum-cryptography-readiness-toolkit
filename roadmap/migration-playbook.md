# Enterprise PQC Migration Playbook

## Purpose

This playbook provides a practical structure for moving from readiness assessment to controlled migration planning. It should be adapted to the organisation's business services, technology environment, risk appetite and applicable obligations.

## Programme workstreams

| Workstream | Main responsibilities | Outputs |
|---|---|---|
| Governance and risk | Sponsorship, scope, policy, decisions and reporting | Charter, RACI and risk register |
| Cryptographic visibility | Inventory across systems and suppliers | Inventory, coverage statement and evidence gaps |
| Architecture and engineering | Standards profiles, design and crypto agility | Architecture decisions and design requirements |
| PKI and key management | Certificates, trust stores, HSM, KMS and key lifecycle | PKI transition plan |
| Applications and products | Libraries, APIs, signatures, clients and data formats | Application backlog and test plans |
| Supplier management | Product evidence, roadmaps and contractual actions | Vendor assessments and dependency register |
| Testing and operations | Interoperability, performance, change and rollback | Test results and operating procedures |

## Phase 0: Mobilise

Appoint an executive sponsor, programme owner and working group. Define scope, critical services, reporting, evidence handling and risk approval. Identify long-lived sensitive information and critical external dependencies.

**Expected output:** approved charter, roles, scope and discovery funding.

## Phase 1: Discover

Build an inventory using architecture records, configuration reviews, owner interviews and supplier evidence. Include applications, infrastructure, protocols, certificates, identity, HSM and KMS, backups, archives, cloud services and third parties.

Record cryptographic purpose, owner, business service, implementation, protocol, evidence and confidence. Identify unknowns and exclusions.

**Expected output:** initial inventory and documented coverage limitations.

## Phase 2: Assess and prioritise

Assess business impact, data sensitivity, confidentiality lifetime, cryptographic use, exposure and dependency. Assess migration complexity separately. Identify supplier blockers and systems with long replacement cycles.

**Expected output:** prioritised action list, risk owners and agreed treatment decisions.

## Phase 3: Design the target state

Map use cases to applicable final standards and current protocol profiles. Confirm product support at version, region and configuration level. Review cryptographic agility, PKI, key management, hardware support and operational constraints.

**Expected output:** approved target-state decisions and architecture requirements.

## Phase 4: Pilot and validate

Choose representative workloads with clear ownership and rollback paths. Test interoperability, performance, capacity, certificate validation, failure behaviour, logging and downgrade protections. Record test assumptions and results.

**Expected output:** pilot evidence and approved acceptance criteria.

## Phase 5: Migrate in controlled waves

Sequence work by risk, service criticality, dependency and product lifecycle. Align changes with application, network, PKI, infrastructure and supplier release schedules. Use change control, staged deployment and approved rollback procedures.

**Expected output:** production changes with service owner acceptance and operational handover.

## Phase 6: Sustain

Maintain the inventory and standards register. Review supplier support, exceptions, residual risk and product lifecycle. Integrate PQC requirements into procurement, solution design and software development practices.

**Expected output:** ongoing governance and management reporting.

## Planning record

For each work package, record:
- Business service and asset identifiers.
- Current cryptographic use and evidence.
- Target profile and rationale.
- Product versions, suppliers and dependencies.
- Scope, assumptions and exclusions.
- Accountable owner and delivery team.
- Test cases and acceptance criteria.
- Performance and compatibility constraints.
- Change window, rollback and support arrangements.
- Risk decisions and residual risk.
- Budget, milestones and completion evidence.

Use the [PQC action plan](../templates/pqc-action-plan.csv) as a working register.

## Management reporting

Report inventory coverage and confidence, critical unknowns, priority suppliers and evidence gaps, target-state decisions, pilot outcomes, exceptions, residual risk, resource constraints and decisions required from leadership.

A programme should not be declared complete solely because a PQC-capable component has been deployed in selected infrastructure. Completion should reflect the defined scope, dependency closure, tested operation, supplier coverage and approved residual risk.

**Author:** Santosh Pillai  
**Website:** https://santoshpillai.com  
**LinkedIn:** https://www.linkedin.com/in/santhoshk1/
