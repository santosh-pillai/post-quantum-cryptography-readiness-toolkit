# PQC Standards and Reference Guide

This page provides a starting point for research and assessment. The issuing organisations remain authoritative. Read the relevant publication and check its status, revisions and errata before using it in a design, procurement decision or organisational policy.

## NIST publications

| Publication | Subject | Relevance to an organisation |
|---|---|---|
| [FIPS 203](https://csrc.nist.gov/pubs/fips/203/final) | ML-KEM | Key encapsulation and establishment of shared secret material |
| [FIPS 204](https://csrc.nist.gov/pubs/fips/204/final) | ML-DSA | Digital-signature use cases and verification dependencies |
| [FIPS 205](https://csrc.nist.gov/pubs/fips/205/final) | SLH-DSA | Stateless hash-based digital signatures |
| [SP 800-227](https://csrc.nist.gov/pubs/sp/800/227/final) | Recommendations for Key-Encapsulation Mechanisms | Guidance on KEM properties, applications and secure use |
| [IR 8547](https://csrc.nist.gov/pubs/ir/8547/final) | Transition to Post-Quantum Cryptography Standards | NIST's approach to transition away from quantum-vulnerable standards |
| [CSWP 39upd1](https://csrc.nist.gov/pubs/cswp/39/upd1/final) | Considerations for Achieving Crypto Agility: Strategies and Practices | Approaches to changing cryptographic algorithms and implementations while maintaining security and operations |

NIST published FIPS 203, FIPS 204 and FIPS 205 as final standards on 13 August 2024. SP 800-227 was published as final on 18 September 2025. CSWP 39upd1 was published as final on 29 June 2026. IR 8547 was published as final on 27 October 2026.

## How to interpret the standards

FIPS 203 specifies ML-KEM, which is used to establish shared secret material. The resulting secret can be used with symmetric cryptographic algorithms for tasks such as encryption and authentication.

FIPS 204 and FIPS 205 specify signature algorithms. They support different signature use cases and have different performance and operational characteristics.

An organisation should not select an algorithm by name alone. Consider the use case, security requirements, protocol profile, product support, implementation validation, key management and interoperability.

## Other useful sources

- [NIST PQC publications](https://csrc.nist.gov/Projects/Post-Quantum-Cryptography/publications)
- [NIST NCCoE Migration to PQC](https://pages.nist.gov/nccoe-migration-post-quantum-cryptography/)
- [NIST Cryptographic Standards and Guidelines](https://csrc.nist.gov/projects/cryptographic-standards-and-guidelines)
- [NIST Cybersecurity Framework](https://www.nist.gov/cyberframework)
- [IETF RFC Editor](https://www.rfc-editor.org/)
- [ETSI Quantum Safe Cryptography](https://www.etsi.org/technologies/quantum-safe-cryptography)
- [Open Quantum Safe](https://openquantumsafe.org/)

Open Quantum Safe is useful for technical research and experimentation. Experimental libraries or integrations should not be treated as production assurance.

## Keeping a standards register

For each reference, record:
- Publication identifier and title.
- Issuing organisation.
- Publication status.
- Publication date and date last checked.
- Relevant sections or profiles.
- Products, protocols or business services affected.
- Applicability decision and rationale.
- Owner and next review date.

Distinguish final publications from drafts, proposals and working group activity. Do not treat a guidance document as a legal or regulatory obligation unless its applicability has been established for the relevant organisation and jurisdiction.

## Checking supplier statements

Ask suppliers to identify the exact standard, protocol profile, product, version, edition, region and configuration. Confirm whether the capability is generally available, in preview, planned or experimental. Request product documentation, release notes and test evidence.

The existence of a published standard does not prove that a particular product implements it or that the implementation is suitable for a specific workload.

**Author:** Santosh Pillai  
**Website:** https://santoshpillai.com  
**LinkedIn:** https://www.linkedin.com/in/santhoshk1/
