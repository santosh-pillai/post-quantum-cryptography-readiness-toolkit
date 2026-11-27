# PQC Vendor Assessment Questionnaire

## Purpose

Use this questionnaire to understand a supplier's readiness to support post-quantum cryptography in the specific product or service provided to your organisation.

A supplier may support PQC in one product or region but not another. Ask for evidence that applies to the actual product, version, configuration and deployment model.

This questionnaire supports third-party due diligence. It is not a certification or product security approval.

## Supplier and product information

| Field | Response |
|---|---|
| Supplier | [Name] |
| Product or service | [Name] |
| Product version, SKU or edition | [Details] |
| Deployment model | [SaaS / hosted / on-premises / hybrid / embedded] |
| Region or environment | [Details] |
| Business service supported | [Details] |
| Supplier contact | [Name and role] |
| Response date | [YYYY-MM-DD] |
| Evidence references | [Document or URL] |

For each question, record Yes, Partially, No, Unknown or Not applicable. Explain the response and identify supporting evidence. A Not applicable response needs a reason.

## 1. Cryptographic visibility and governance

1. Does the supplier maintain an inventory of cryptographic algorithms, protocols, certificates, key types and dependencies used by this product?
2. Can the supplier identify where public-key cryptography is used for key establishment, signatures, authentication, identity and software trust?
3. Is there an accountable owner for the supplier's PQC transition programme?
4. Has the supplier assessed the product's use of RSA, finite-field Diffie-Hellman, ECDH, ECDSA and other quantum-vulnerable public-key mechanisms?
5. Can the supplier provide the scope, date, assumptions and limitations of the assessment?

## 2. Current product support

6. Which final NIST PQC standards are supported today, and for which use cases?
7. Is ML-KEM supported for key establishment? Identify the product version, protocol profile and configuration.
8. Are ML-DSA or SLH-DSA supported for signature use cases? Identify the relevant workflows and product versions.
9. Does the service support a hybrid key-establishment profile? Identify the applicable published specification.
10. Is each capability generally available, in preview, planned or used only in research?
11. Does support require customer configuration, additional licensing, a specific region or a client upgrade?

## 3. Protocols, PKI and interoperability

12. Which protocols and interfaces are covered, including TLS, SSH, VPN, API, identity federation, code signing and firmware updates?
13. Are certificate issuance, validation, trust stores, revocation and renewal processes addressed?
14. What changes are required for clients, browsers, agents, SDKs, gateways, partners or hardware?
15. Has interoperability testing been completed with independent implementations? Provide scope, date, versions and results.
16. Could larger keys, signatures, certificates or handshakes affect network, storage, device or protocol limits?

## 4. Operations and assurance

17. Are performance and capacity results available for representative workloads?
18. Can monitoring identify the cryptographic profile, negotiation failures, policy violations and fallback events?
19. Are downgrade and fallback behaviours documented and tested?
20. Are migration, rollback, incident response and customer support procedures available?
21. Are HSM, KMS and hardware dependencies documented, including relevant validation status?
22. How does the supplier review standards changes, errata and implementation vulnerabilities?

## 5. Roadmap and commitments

23. What are the planned milestones for unsupported use cases?
24. Which changes depend on the supplier, customer, partner or hardware provider?
25. Which product versions and service tiers will receive support?
26. How will customers be notified about material changes to algorithms, protocols and cryptographic components?
27. Can support commitments, migration responsibilities and product limitations be documented contractually?

## Evidence to request

- Product-specific cryptographic architecture or inventory summary.
- Product support matrix and release notes.
- Standards and protocol profile mapping.
- Interoperability and performance test evidence.
- PKI, certificate and key lifecycle documentation.
- HSM or KMS compatibility and validation evidence where applicable.
- Migration roadmap with current availability status.
- Rollback guidance and known limitations.

## Supplier declaration and customer review

**Supplier summary:** [Record the supplier's position and known limitations.]

**Evidence confidence:** [Verified / Corroborated / Declared / Unknown]

**Customer validation required:** [List tests or technical checks.]

**Assessment outcome:** [Sufficient / Conditional / Insufficient evidence]

**Actions, owners and target dates:** [Enter.]

Unknown answers should be treated as evidence gaps. A general statement that a product is quantum-ready is not sufficient without product, version, region, configuration and use-case details.

**Author:** Santosh Pillai  
**Website:** https://santoshpillai.com  
**LinkedIn:** https://www.linkedin.com/in/santhoshk1/
