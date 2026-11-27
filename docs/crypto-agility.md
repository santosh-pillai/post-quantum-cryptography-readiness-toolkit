# Cryptographic Agility Guide

## What cryptographic agility means

Cryptographic agility is the ability to change cryptographic algorithms, protocols, keys and implementations in a controlled way while maintaining security and business operations.

It is not a single product feature. It is a design and governance capability that helps an organisation respond to standards changes, implementation weaknesses, product updates and new cryptographic requirements.

NIST CSWP 39upd1, Considerations for Achieving Crypto Agility: Strategies and Practices, is a useful primary reference.

## Design principles

### Keep business logic separate from algorithm choices

Where appropriate, avoid hard-coding cryptographic choices throughout application business logic. Use reviewed interfaces and approved libraries. Keep algorithm selection under controlled policy.

### Maintain approved profiles

Define approved algorithms, parameters, protocols and use cases. Record owners, version history, review dates and deprecation criteria. A profile should explain where it is suitable and what constraints apply.

### Maintain an inventory

Link cryptographic profiles to applications, services, certificates, keys, suppliers and business owners. A change cannot be planned reliably if the affected systems are unknown.

### Control changes

Define change approval, staged deployment, testing, monitoring, rollback and exception handling. Do not allow uncontrolled algorithm negotiation or fallback.

### Test interoperability

Changes may affect both sides of a connection, certificate validation, trust stores, hardware and partner systems. Test representative end-to-end workflows before production rollout.

## Capabilities to assess

| Capability | Review question |
|---|---|
| Governance | Is there an accountable owner for cryptographic policy? |
| Design | Can cryptographic choices be changed without redesigning unrelated business logic? |
| Configuration | Are algorithms and parameters centrally governed and auditable? |
| Inventory | Can the organisation identify every affected service and dependency? |
| Protocol support | Can endpoints enforce approved profiles? |
| PKI | Can certificate authorities, trust stores and relying parties transition together? |
| Key management | Can key lifecycle processes support the relevant key types? |
| Suppliers | Can vendors support a planned change within the service lifecycle? |
| Testing | Are interoperability, performance, failure and rollback tests defined? |
| Operations | Can changes be monitored, supported and investigated? |

## Hybrid cryptography

Hybrid key establishment may combine classical and post-quantum components in a protocol-defined construction. It can be useful during transition where an appropriate standard or published profile and product support exist.

Before using a hybrid approach:
- Identify the exact protocol profile and specification.
- Confirm compatibility on both sides.
- Understand how the combined secret is derived.
- Review downgrade protection and fallback.
- Test performance, logging, interoperability and failure handling.
- Confirm product version and support status.

Do not invent a custom combiner or assume that every hybrid mode offers the same security properties.

## Measures of progress

Possible measures include:
- Critical services with validated cryptographic ownership.
- Inventory records with current evidence.
- Critical suppliers with product-specific support statements.
- Unsupported or unowned cryptographic dependencies.
- Priority services with approved target-state decisions.
- Pilots that meet interoperability and performance criteria.
- Exceptions with owners and review dates.

Report the scope and denominator for each measure. A single readiness percentage can hide important weaknesses.

## Common mistakes

Avoid hard-coded algorithm choices, unreviewed fallback behaviour, custom cryptographic protocol designs, unverified supplier claims and inventories without accountable owners. Do not treat migration complexity as evidence that cryptographic exposure is low.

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
