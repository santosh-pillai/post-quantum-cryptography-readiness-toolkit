# Enterprise PQC Assessment Methodology

## Purpose

This guide describes a practical approach to assessing an organisation's readiness for post-quantum cryptography. It is intended to support a structured baseline and a migration plan that reflects the organisation's business services, technology environment and risk appetite.

Use it alongside the [readiness questionnaire](../assessment/pqc-readiness-questionnaire.md), [scoring guide](../tools/pqc-assessment-scoring-guide.md), [cryptographic inventory guide](cryptographic-inventory-guide.md) and [risk prioritisation matrix](../assessment/pqc-risk-prioritization-matrix.md).

## Principles

1. Start with business services and information, not only a list of technologies.
2. Record evidence, ownership, source and date for important findings.
3. Treat unknown information as a gap requiring follow-up.
4. Identify the purpose of each cryptographic mechanism.
5. Include cloud, SaaS, suppliers and managed services.
6. Assess cryptographic risk separately from migration complexity.
7. Use current standards and tested product capabilities.
8. Revisit the inventory and assessment when technology, suppliers or standards change.

## Roles

| Role | Responsibility |
|---|---|
| Executive sponsor | Set direction, approve priorities and resolve cross-functional issues |
| Programme owner | Coordinate scope, assessment, reporting and delivery |
| Information security | Define assessment criteria, review evidence and oversee risk |
| Enterprise architecture | Map business services and technology dependencies |
| PKI and cryptography specialists | Validate cryptographic purpose, standards and implementation details |
| Infrastructure and cloud teams | Provide platform and configuration evidence |
| Application and product owners | Confirm business purpose, service criticality and dependencies |
| Data owners, privacy and legal | Establish sensitivity, retention and confidentiality requirements |
| Procurement and third-party risk | Obtain supplier evidence and manage contractual actions |
| Internal audit and risk | Review scope, evidence quality and control design |

## Assessment phases

### 1. Define the scope

Identify the sponsor, programme owner, working group, critical services, business units, technology environments and suppliers. Agree how evidence will be stored and protected. Document exclusions and the reasons for them.

**Output:** assessment scope, RACI, stakeholder list and plan.

### 2. Discover cryptographic use

Review applications, infrastructure, protocols, identity services, PKI, certificates, HSMs, KMS, backup, archival systems, cloud services, software libraries and third-party dependencies.

Record the algorithm, purpose, implementation, product version, owner, service and dependency where known. Do not collect private keys or secret material.

**Output:** initial cryptographic inventory with a coverage statement.

### 3. Validate the information

Ask system owners and suppliers to confirm material records. Verify whether public-key cryptography is used for key establishment, signatures, authentication or another purpose. Record the data being protected, confidentiality lifetime, protocol and dependencies.

Record the evidence source, date and confidence. Identify assumptions and unresolved questions.

**Output:** validated inventory and evidence gap register.

### 4. Assess and prioritise

Consider business criticality, information sensitivity, confidentiality lifetime, cryptographic purpose, external exposure and the impact of failure or disclosure. Consider integrity and authenticity requirements for signatures.

Assess migration complexity separately. Include legacy platforms, vendor readiness, hardware limitations, interoperability, product lifecycle and cryptographic agility.

**Output:** risk assessment, priority list, ownership and agreed next steps.

### 5. Evaluate target options

Map relevant use cases to current standards and applicable protocol profiles. Confirm that the required capability is supported in the product and version that will actually be used. Consider HSM and key-management support, certificate lifecycles, performance, compatibility and operational support.

**Output:** target-state options and architecture decisions.

### 6. Plan and test

Define pilot scope, test cases, success criteria, performance thresholds, rollback steps, change approvals and support arrangements. Test with representative clients, partners and dependent services.

**Output:** tested migration plan and approved work packages.

### 7. Govern the transition

Track inventory changes, supplier evidence, exceptions, residual risk, milestones and decisions. Update procurement and architecture guidance. Review standards and supplier support periodically.

**Output:** ongoing management reporting and controlled updates.

## Evidence confidence

Use a simple evidence description:
- **Verified:** supported by current configuration, product documentation or test evidence.
- **Corroborated:** supported by more than one credible source but not directly tested.
- **Declared:** based on an owner or supplier statement without independent confirmation.
- **Unknown:** evidence is missing, outdated or inconsistent.

Confidence is not a risk rating. A material exposure can be well evidenced. A low-confidence record may conceal a significant issue.

## Quality review

Before closing an assessment, confirm that:
- The scope and exclusions are approved.
- Material findings can be traced to evidence.
- Cryptographic purpose and protocol are understood.
- Unknowns have owners and due dates.
- Critical suppliers and cloud dependencies have been considered.
- Risk and complexity have been assessed separately.
- Target-state decisions cite current standards and product evidence.
- Owners, assumptions and approval decisions are recorded.

This methodology is an assessment aid. Adapt it to applicable laws, regulations, sector requirements and organisational policies.

**Author:** Santosh Pillai  
**Website:** https://santoshpillai.com  
**LinkedIn:** https://www.linkedin.com/in/santhoshk1/
