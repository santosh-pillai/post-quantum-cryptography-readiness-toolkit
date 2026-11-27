# Enterprise PQC Migration Roadmap

## Purpose

This roadmap provides a structured approach for moving from readiness assessment to a controlled post-quantum cryptography migration programme. It should be adapted to the organisation's services, technology environment, risk appetite and applicable obligations.

## Programme workstreams

| Workstream | Main responsibilities | Expected outputs |
|---|---|---|
| Governance and risk | Sponsorship, scope, policy, decisions and reporting | Charter, RACI and risk register |
| Cryptographic discovery | Inventory and evidence across systems and suppliers | Inventory, coverage statement and gap list |
| Architecture and engineering | Standards profiles, design and cryptographic agility | Architecture decisions and design requirements |
| PKI and key management | Certificates, trust stores, HSM, KMS and key lifecycle | PKI transition plan |
| Applications and products | Libraries, APIs, signatures, clients and data formats | Application remediation backlog and tests |
| Supplier management | Product evidence, roadmap and contractual actions | Vendor assessments and dependency register |
| Testing and operations | Interoperability, performance, change and rollback | Test results and operating procedures |

## Phase 1: Establish governance

Appoint an executive sponsor, programme owner and working group. Define scope, critical services, reporting, evidence handling and risk approval. Identify information that must remain confidential for a long period.

**Deliverables:** approved charter, RACI, scope, stakeholder list and discovery plan.

## Phase 2: Discover cryptographic dependencies

Build an inventory using architecture records, configuration reviews, owner interviews and supplier evidence. Include applications, infrastructure, protocols, certificates, identity, HSM and KMS, backups, archives, cloud services and third parties.

Record cryptographic purpose, owner, business service, implementation, protocol, evidence and confidence. Identify unknowns and exclusions.

**Deliverables:** initial inventory and documented coverage limitations.

## Phase 3: Assess and prioritise

Assess business impact, data sensitivity, confidentiality lifetime, cryptographic use, exposure and dependency. Assess migration complexity separately. Identify supplier blockers and systems with long replacement cycles.

**Deliverables:** prioritised action list, risk owners and treatment decisions.

## Phase 4: Design the target state

Map use cases to applicable final standards and current protocol profiles. Confirm product support at the version, region and configuration level. Review cryptographic agility, PKI, key management, hardware support and operational constraints.

**Deliverables:** approved target-state decisions and architecture requirements.

## Phase 5: Pilot and validate

Choose representative workloads with clear ownership and rollback paths. Test interoperability, performance, capacity, certificate validation, failure behaviour, logging and downgrade protections. Record test assumptions and results.

**Deliverables:** pilot evidence and approved acceptance criteria.

## Phase 6: Migrate in controlled waves

Sequence work according to risk, service criticality, dependencies and product lifecycle. Align changes with application, network, PKI, infrastructure and supplier release schedules. Use change control, staged deployment and approved rollback procedures.

**Deliverables:** production changes, service owner acceptance and operational handover.

## Phase 7: Sustain and improve

Maintain the inventory and standards register. Review supplier support, exceptions, residual risk and product lifecycle. Integrate PQC requirements into procurement, solution design and software development practices.

**Deliverables:** ongoing governance, reporting and periodic review.

## Migration work package

For each work package, record:
- Business service and asset identifiers.
- Current cryptographic use and evidence.
- Target standard or profile and rationale.
- Product versions, suppliers and dependencies.
- Scope, assumptions and exclusions.
- Accountable owner and delivery team.
- Test cases and acceptance criteria.
- Performance and compatibility constraints.
- Change window, rollback and support arrangements.
- Risk decisions and residual risk.
- Budget, milestones and completion evidence.

Use the [migration action plan](migration-action-plan.csv) as a working register.

## Management reporting

Report inventory coverage and confidence, critical unknowns, priority suppliers and evidence gaps, target-state decisions, pilot outcomes, exceptions, residual risk, resource constraints and decisions required from leadership.

A programme should not be declared complete because a PQC-capable component has been deployed in selected infrastructure. Completion should reflect the defined scope, dependency closure, tested operation, supplier coverage and approved residual risk.

**Author:** Santosh Pillai  
**Website:** https://santoshpillai.com  
**LinkedIn:** https://www.linkedin.com/in/santhoshk1/
