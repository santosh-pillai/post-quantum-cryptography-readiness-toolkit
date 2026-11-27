# PQC Risk Prioritisation

## Purpose

This method helps organisations decide which cryptographic dependencies require attention first. It separates the potential impact of cryptographic exposure from the difficulty of changing the affected system.

It is a planning aid, not a probability model, certification or prediction of when cryptographically relevant quantum computers will become available.

## 1. Assess the context

For each business service or inventory entry, understand:
- The business purpose of the system.
- The data it stores, processes or transfers.
- The sensitivity of that information.
- How long the information must remain confidential.
- The role of cryptography in the service.
- The parties that can access the protected information.
- The confidentiality, integrity, authenticity and availability requirements.
- The service's business criticality.

## 2. Assess confidentiality exposure

Consider whether an attacker could collect protected information now and attempt to decrypt it in the future. This is commonly described as harvest now, decrypt later (HNDL).

Review:
- The sensitivity of the information.
- How long the information must remain confidential.
- Whether encrypted traffic or stored ciphertext could be collected or accessed.
- The volume and location of relevant archives, backups and replicated data.
- Whether external providers or partners handle the information.
- The consequences if the information were disclosed after its current protection was undermined.

HNDL is especially relevant where confidentiality requirements extend for many years. Do not use data retention period as a substitute for confidentiality lifetime. The data owner should explain how long the information would remain sensitive if disclosed.

## 3. Assess signature, identity and trust exposure

Digital signatures and public-key trust mechanisms create a related but different risk dimension. Review where signatures support:
- User, service and machine authentication.
- Public key certificates and certificate authorities.
- Code signing, software distribution and firmware updates.
- Document, contract and record signing.
- API and transaction authorisation.
- Blockchain transactions, wallet ownership and validator or consensus operations.
- Trusted update, boot and device identity processes.

Consider the consequences if a vulnerable signature mechanism could no longer provide the expected assurance of authenticity or integrity. Identify dependencies that may be difficult to update, including embedded devices, long-lived certificates, signed archives and supplier-managed platforms.

The confidentiality risk from captured ciphertext and the future trust risk associated with vulnerable signatures should not be collapsed into one scenario. Record both where a service relies on both functions.

## 4. Assess cryptographic exposure

Consider these factors using the organisation's existing risk rating scale.

| Factor | Questions |
|---|---|
| Information lifetime | Would the information remain sensitive for many years? |
| Confidentiality exposure | Could encrypted information be collected or accessed and remain valuable in the future? |
| Signature and trust exposure | Does public-key cryptography support identity, certificates, software signing or trusted transactions? |
| Business impact | What would happen if confidentiality, authenticity or trust were lost? |
| Cryptographic purpose | Is public-key cryptography used for key establishment, signatures, authentication or trust? |
| Dependency | Does the use affect a critical service, supply chain or trust relationship? |
| Evidence confidence | Are the relevant facts verified or still unknown? |

Record evidence and reasoning for each rating. Do not assume that every use of a quantum-vulnerable algorithm has the same risk.

## 5. Assess migration complexity separately

| Factor | Questions |
|---|---|
| Technical dependencies | Are there legacy systems, embedded devices or linked applications? |
| Supplier readiness | Does the supplier support the required standard in the actual product and version? |
| Cryptographic agility | Can the algorithm or protocol be changed through a controlled process? |
| Interoperability | Must partners, clients or other services change at the same time? |
| Performance | Could key, signature or certificate sizes affect network, storage or processing? |
| Lifecycle | Is the system near retirement or expected to remain in service for many years? |
| Testing | Can the proposed change be tested safely before deployment? |

Migration complexity informs sequencing, resources and delivery risk. It does not reduce the underlying cryptographic exposure.

## 6. Suggested priority outcomes

Use the organisation's established risk categories where available. The following descriptions are prompts, not universal thresholds.

**Priority 1: Immediate management attention**  
A critical service or long-lived sensitive information has a material cryptographic dependency, significant confidentiality or trust exposure, evidence gap or supplier constraint that requires prompt investigation and an accountable treatment decision.

**Priority 2: Planned treatment**  
A relevant dependency is known and requires a defined remediation or migration work package. The timing should reflect business impact, confidentiality lifetime, signature and trust dependencies, and technical constraints.

**Priority 3: Monitor and review**  
The assessed exposure is lower based on current evidence, but ownership and review arrangements are still required. Reassess when standards, suppliers or technology change.

**Unclassified: More information required**  
The available evidence is insufficient to make a reliable assessment. Assign an owner and date for discovery rather than treating the item as low risk.

## 7. Recording the decision

For each item record:
- Asset or service identifier.
- Business owner and technical owner.
- Cryptographic purpose and mechanism.
- Information sensitivity and confidentiality period.
- Confidentiality exposure and rationale.
- Signature, identity or trust exposure and rationale.
- Business impact.
- Exposure and dependency.
- Evidence source, date and confidence.
- Risk outcome and rationale.
- Migration complexity.
- Treatment decision.
- Risk owner and target date.
- Review date and residual risk.

## 8. Treatment choices

Possible treatments include:
- Further discovery or validation.
- Supplier engagement and evidence request.
- Architecture change or cryptographic agility improvement.
- Product upgrade or replacement planning.
- Controlled pilot and migration.
- Time-bound exception with a named risk owner.
- Acceptance through the organisation's established risk process.

A compensating measure does not automatically remove cryptographic exposure. Record residual risk and why the treatment is appropriate.

## 9. Review

Review priorities when business services, data classifications, supplier products, cryptographic standards or implementation details change. The risk assessment should remain connected to the inventory and the migration action plan.

**Author:** Santosh Pillai  
**Website:** https://santoshpillai.com  
**LinkedIn:** https://www.linkedin.com/in/santhoshk1/
