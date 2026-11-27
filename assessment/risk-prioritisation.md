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
- The integrity, authenticity and availability requirements.
- The service's business criticality.

## 2. Assess cryptographic exposure

Consider these factors using the organisation's existing risk rating scale.

| Factor | Questions |
|---|---|
| Information lifetime | Would the information remain sensitive for many years? |
| Business impact | What would happen if confidentiality, authenticity or trust were lost? |
| Cryptographic purpose | Is public-key cryptography used for key establishment, signatures, authentication or trust? |
| Exposure | Can the relevant information or traffic be collected by external parties? |
| Dependency | Does the use affect a critical service, supply chain or trust relationship? |
| Evidence confidence | Are the relevant facts verified or still unknown? |

Record the evidence and reasoning for each rating. Do not assume that every use of a quantum-vulnerable algorithm has the same risk.

## 3. Assess migration complexity separately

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

## 4. Suggested priority outcomes

Use the organisation's established risk categories where available. The following descriptions are prompts, not universal thresholds.

**Priority 1: Immediate management attention**  
A critical service or long-lived sensitive information has a material cryptographic dependency, evidence gap or supplier constraint that requires prompt investigation and an accountable treatment decision.

**Priority 2: Planned treatment**  
A relevant dependency is known and requires a defined remediation or migration work package. The timing should reflect business impact, confidentiality lifetime and technical constraints.

**Priority 3: Monitor and review**  
The assessed exposure is lower based on current evidence, but ownership and review arrangements are still required. Reassess when standards, suppliers or technology change.

**Unclassified: More information required**  
The available evidence is insufficient to make a reliable assessment. Assign an owner and date for discovery rather than treating the item as low risk.

## 5. Recording the decision

For each item record:
- Asset or service identifier.
- Business owner and technical owner.
- Cryptographic purpose and mechanism.
- Information sensitivity and confidentiality period.
- Business impact.
- Exposure and dependency.
- Evidence source, date and confidence.
- Risk outcome and rationale.
- Migration complexity.
- Treatment decision.
- Risk owner and target date.
- Review date and residual risk.

## 6. Treatment choices

Possible treatments include:
- Further discovery or validation.
- Supplier engagement and evidence request.
- Architecture change or cryptographic agility improvement.
- Product upgrade or replacement planning.
- Controlled pilot and migration.
- Time-bound exception with a named risk owner.
- Acceptance through the organisation's established risk process.

A compensating measure does not automatically remove cryptographic exposure. Record residual risk and why the treatment is appropriate.

## 7. Review

Review priorities when business services, data classifications, supplier products, cryptographic standards or implementation details change. The risk assessment should remain connected to the inventory and the migration action plan.

**Author:** Santosh Pillai  
**Website:** https://santoshpillai.com  
**LinkedIn:** https://www.linkedin.com/in/santhoshk1/
