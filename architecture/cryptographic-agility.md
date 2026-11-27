# Cryptographic Agility

## What it means

Cryptographic agility is an organisation's ability to change cryptographic algorithms, protocols, keys and implementations through a controlled process while maintaining security and business operations.

It is not a single product feature. It is a design and governance capability that helps an organisation respond to changes in standards, implementation weaknesses, product support and future technology requirements.

NIST CSWP 39upd1, Considerations for Achieving Crypto Agility: Strategies and Practices, is a useful reference for this subject.

## Design principles

### Separate business logic from cryptographic choices

Where appropriate, avoid hard-coding algorithm choices throughout application business logic. Use established libraries and reviewed interfaces. Keep algorithm selection under controlled policy.

### Maintain approved profiles

Define approved algorithms, parameters, protocols and use cases. Record the owner, rationale, version, review date and retirement criteria.

### Maintain an inventory

Link cryptographic profiles to applications, services, certificates, keys, suppliers and business owners. Changes cannot be planned reliably when the affected systems are unknown.

### Control changes

Define approval, staged deployment, testing, monitoring, rollback and exception handling. Avoid uncontrolled negotiation or silent fallback to weaker algorithms.

### Test interoperability

A change may affect both sides of a connection, certificate validation, trust stores, hardware and partner systems. Test representative workflows before production rollout.

## Capabilities to assess

| Capability | Review question |
|---|---|
| Governance | Is there an accountable owner for cryptographic policy? |
| Design | Can cryptographic choices be changed without redesigning unrelated business logic? |
| Configuration | Are algorithms and parameters centrally governed and auditable? |
| Inventory | Can the organisation identify all affected services and dependencies? |
| Protocols | Can endpoints enforce approved profiles? |
| PKI | Can certificate authorities, trust stores and relying parties transition together? |
| Key management | Can key lifecycle processes support the required key types? |
| Suppliers | Can vendors support the transition within the service lifecycle? |
| Testing | Are interoperability, performance, failure and rollback tests defined? |
| Operations | Can changes be monitored and supported? |

## Hybrid cryptography

A hybrid key-establishment approach may combine classical and post-quantum components in a protocol-defined construction. It may be appropriate where a reviewed profile and product support exist.

Before using a hybrid approach:
- Identify the exact protocol profile and specification.
- Confirm support on both sides.
- Understand how the combined secret is derived.
- Review downgrade protection and fallback.
- Test performance, logging, failure and interoperability.
- Confirm the product version and support status.

Do not invent a custom combiner or assume every hybrid mode has the same security properties.

## Progress measures

Possible measures include critical services with validated cryptographic ownership, inventory records with current evidence, suppliers with product-specific support statements, unsupported dependencies, approved target-state decisions, pilots meeting acceptance criteria and exceptions with owners and review dates.

Report the scope and denominator for each measure. A single maturity score can hide weaknesses.

## Common mistakes

Avoid hard-coded algorithm choices, unreviewed fallback behaviour, custom cryptographic protocols, unverified supplier claims and inventories without accountable owners. Do not treat migration complexity as evidence that cryptographic exposure is low.

## Checklist

- [ ] Cryptographic policy has an accountable owner.
- [ ] Approved profiles have version history and review dates.
- [ ] Inventory records are linked to services and suppliers.
- [ ] Changes have documented testing and rollback procedures.
- [ ] Downgrade and compatibility behaviour is reviewed.
- [ ] Supplier capabilities are confirmed for actual products and versions.
- [ ] Exceptions are documented and time-bound.
- [ ] Standards and implementation guidance are reviewed periodically.

**Author:** Santosh Pillai  
**Website:** https://santoshpillai.com  
**LinkedIn:** https://www.linkedin.com/in/santhoshk1/
