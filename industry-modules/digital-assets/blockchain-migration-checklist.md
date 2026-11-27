# Blockchain and Digital Asset PQC Migration Checklist

## Purpose

Use this checklist to organise migration planning for digital asset services. It complements the enterprise [PQC Migration Roadmap](../../migration/enterprise-migration-roadmap.md). It is not a protocol migration runbook or a cryptographic implementation specification.

## 1. Scope and ownership

- [ ] Identify business services, assets, networks, tokens and wallet types in scope.
- [ ] Identify accountable business, security, architecture and custody owners.
- [ ] Document which components are controlled by the organisation.
- [ ] Identify dependencies controlled by network governance, suppliers, validators or other ecosystem participants.
- [ ] Define customer, legal, operational and service continuity constraints.
- [ ] Record exclusions and assumptions.

## 2. Cryptographic discovery

- [ ] Inventory wallet and account models for every supported network.
- [ ] Record signature algorithms, key types, derivation methods and protocol versions.
- [ ] Assess when public keys become observable for each relevant transaction and address model.
- [ ] Inventory HSM, KMS, signing services, MultiSig and MPC dependencies.
- [ ] Identify validator, consensus, node, bridge, guardian, oracle and smart contract dependencies.
- [ ] Record cryptographic libraries, APIs, firmware and external services.
- [ ] Link component records to the enterprise cryptographic inventory and CBOM where appropriate.
- [ ] Validate material records with suppliers and technical owners.

## 3. Risk and prioritisation

- [ ] Assess confidentiality exposure separately from signature, ownership and transaction trust exposure.
- [ ] Identify long-lived tokenised assets and records with enduring ownership or legal significance.
- [ ] Assess customer impact if wallet signing or network verification mechanisms become unsupported.
- [ ] Identify networks where a protocol-level upgrade or coordinated ecosystem change may be required.
- [ ] Assess bridge, oracle and cross-chain dependencies.
- [ ] Record evidence gaps, migration constraints and residual risk.
- [ ] Assign accountable risk owners and target review dates.

## 4. Target-state design

- [ ] Identify applicable final standards and published protocol profiles.
- [ ] Confirm that target mechanisms are supported by the relevant network and product ecosystem.
- [ ] Avoid custom cryptographic algorithms and bespoke protocol constructions.
- [ ] Assess changes to address formats, transaction encoding, signature verification and key derivation.
- [ ] Assess HSM, wallet, custody, node and hardware compatibility.
- [ ] Document alternatives, assumptions, external dependencies and design approvals.
- [ ] Confirm how legacy assets and wallets will be treated.

## 5. Supplier and ecosystem coordination

- [ ] Obtain product-specific PQC support evidence from custody and wallet suppliers.
- [ ] Obtain HSM and signing platform support statements for actual deployed models and firmware.
- [ ] Review network governance proposals and official protocol roadmaps.
- [ ] Engage relevant validators, node operators, bridges, exchanges and counterparties.
- [ ] Record supplier commitments, dependencies, product lifecycle and delivery dates.
- [ ] Distinguish general research announcements from production support.

## 6. Testing and assurance

- [ ] Define representative wallet, custody and transaction use cases.
- [ ] Test signing and verification interoperability.
- [ ] Test transaction size, throughput, latency, storage and fee impacts where relevant.
- [ ] Test approval policies, quorum behaviour and recovery arrangements.
- [ ] Test customer wallet migration and ownership continuity.
- [ ] Test failure handling, rollback, monitoring and incident response.
- [ ] Confirm security review and independent validation appropriate to the change.
- [ ] Record test evidence, limitations and acceptance decisions.

## 7. Controlled migration

- [ ] Define migration waves based on exposure, dependency and service criticality.
- [ ] Confirm migration authority and approvals for each network or service.
- [ ] Establish customer communication and support arrangements.
- [ ] Define treatment for inactive, lost, legacy and unsupported wallets.
- [ ] Coordinate network or protocol changes with relevant ecosystem participants.
- [ ] Maintain operational controls during any approved transition period.
- [ ] Track successful migration and unresolved dependencies.
- [ ] Retire legacy mechanisms only when the defined scope and dependencies permit it.

## 8. Governance and ongoing review

- [ ] Record approved exceptions and residual risks.
- [ ] Maintain current cryptographic and component inventories.
- [ ] Review standards, protocol and supplier changes.
- [ ] Report progress, evidence coverage and external dependencies to management.
- [ ] Review customer and operational impacts after migration.
- [ ] Reassess when network upgrades, product changes or new technical guidance materially affect the design.

## Migration work package record

| Field | Record |
|---|---|
| Service, network and component | [Details] |
| Existing cryptographic mechanism | [Details and evidence] |
| Target standard or protocol profile | [Reference and rationale] |
| Control boundary | [Organisation, supplier, network governance, shared] |
| Owner and delivery team | [Details] |
| Supplier and ecosystem dependencies | [Details] |
| Test and acceptance criteria | [Details] |
| Customer and operational impact | [Details] |
| Change and recovery plan | [Details] |
| Residual risk and approval | [Details] |
| Target date and evidence of completion | [Details] |

**Author:** Santosh Pillai  
**Website:** https://santoshpillai.com  
**LinkedIn:** https://www.linkedin.com/in/santhoshk1/
