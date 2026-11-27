# PQC Vendor Readiness Questionnaire

## Purpose

Use this questionnaire to understand a supplier's readiness to support post-quantum cryptography in a specific product or service. A supplier may support PQC in one product, version or region but not another. Ask for evidence that applies to the service your organisation actually uses.

This questionnaire is a due-diligence aid. It is not a certification or product security approval.

## Supplier and product details

| Field | Response |
|---|---|
| Supplier | [Enter] |
| Product or service | [Enter] |
| Product version, SKU or edition | [Enter] |
| Deployment model | [SaaS / hosted / on-premises / hybrid / embedded / other] |
| Region or environment | [Enter] |
| Business service supported | [Enter] |
| Supplier contact | [Enter] |
| Response owner and role | [Enter] |
| Questionnaire date | [YYYY-MM-DD] |
| Evidence references | [Enter] |

For each question, record Yes, Partially, No, Unknown or Not applicable. Explain the response and reference supporting evidence. A Not applicable answer requires a reason.

## A. Cryptographic visibility and governance

1. Does the supplier maintain an inventory of cryptographic algorithms, protocols, certificates, key types and dependencies used by this product?
2. Can the supplier identify where public-key cryptography is used for key establishment, signatures, authentication, identity or software trust?
3. Is there an accountable owner for the supplier's PQC transition programme?
4. Has the supplier assessed the product's use of RSA, finite-field Diffie-Hellman, ECDH, ECDSA and other quantum-vulnerable public-key mechanisms?
5. Can the supplier provide the scope, date, assumptions and limitations of that assessment?

## B. Current product support

6. Which final NIST PQC standards are supported today, and for which use cases?
7. Is ML-KEM supported for key establishment? Identify the product version, protocol profile and configuration.
8. Are ML-DSA or SLH-DSA supported for signature use cases? Identify the exact workflows and versions.
9. Does the service support a hybrid key-establishment profile? Identify the relevant specification.
10. Is each capability generally available, in preview, on a roadmap or only used in research?
11. Is customer configuration, additional licensing, a different region or a client upgrade required?

## C. Protocols, PKI and interoperability

12. Which interfaces and protocols are covered, such as TLS, SSH, VPN, API, identity federation, code signing or firmware updates?
13. Are certificate issuance, certificate validation, trust stores, revocation and renewal processes addressed?
14. What changes are required for clients, browsers, agents, SDKs, gateways, partners or hardware?
15. Has the supplier completed interoperability testing with independent implementations? Provide the scope, participants, date and results.
16. Could key, signature, certificate or handshake sizes affect network, storage, device or protocol limits?

## D. Operations and assurance

17. Are representative performance and capacity results available?
18. Can monitoring identify the cryptographic profile, negotiation failures, policy violations and fallback events?
19. Are downgrade and fallback behaviours documented and tested?
20. Are migration, rollback, incident response and customer support procedures available?
21. Are HSM, KMS and hardware dependencies documented, including validation status where relevant?
22. How does the supplier review standards changes, errata and cryptographic implementation vulnerabilities?

## E. Roadmap and commitments

23. What are the milestones for use cases that are not yet supported?
24. Which changes depend on the supplier, customer, partner or hardware provider?
25. Which product versions and service tiers will receive support?
26. How will customers be notified about material changes to algorithms, protocols and cryptographic components?
27. Can the key commitments, supported configurations and migration responsibilities be included in the contract?

## Evidence to request

- Product-specific cryptographic architecture or inventory summary.
- Support matrix and release notes.
- Standards and protocol profile mapping.
- Interoperability and performance test evidence.
- PKI, certificate and key lifecycle documentation.
- HSM or KMS compatibility and validation evidence where applicable.
- Migration roadmap with availability status and milestones.
- Rollback guidance and known limitations.

## Supplier declaration and customer review

**Supplier summary:** [Record the supplier's position and known limitations.]

**Evidence quality:** [Verified / Corroborated / Declared / Unknown]

**Customer validation required:** [List technical checks or tests.]

**Assessment outcome:** [Sufficient / Conditional / Insufficient evidence]

**Actions, owners and target dates:** [Enter.]

Unknown answers should be treated as evidence gaps. A general claim that a supplier is quantum-ready is not enough without product, version, region, configuration and use-case detail.

**Author:** Santosh Pillai  
**Website:** https://santoshpillai.com  
**LinkedIn:** https://www.linkedin.com/in/santhoshk1/
