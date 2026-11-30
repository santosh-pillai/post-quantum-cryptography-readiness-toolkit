# Primary References

Post-Quantum Cryptography Readiness Toolkit is an independent resource. The issuing organisations remain authoritative. Check each publication page for its current status, errata, revisions and related guidance before relying on it.

## NIST standards and guidance

| Publication | Subject | Publication status |
|---|---|---|
| [FIPS 203](https://csrc.nist.gov/pubs/fips/203/final) | Module-Lattice-Based Key-Encapsulation Mechanism Standard (ML-KEM) | Final, 2024-08-13 |
| [FIPS 204](https://csrc.nist.gov/pubs/fips/204/final) | Module-Lattice-Based Digital Signature Standard (ML-DSA) | Final, 2024-08-13 |
| [FIPS 205](https://csrc.nist.gov/pubs/fips/205/final) | Stateless Hash-Based Digital Signature Standard (SLH-DSA) | Final, 2024-08-13 |
| [SP 800-227](https://csrc.nist.gov/pubs/sp/800/227/final) | Recommendations for Key-Encapsulation Mechanisms | Final, 2025-09-18 |
| [IR 8547](https://csrc.nist.gov/pubs/ir/8547/final) | Transition to Post-Quantum Cryptography Standards | Final, 2026-10-27 |
| [CSWP 39upd1](https://csrc.nist.gov/pubs/cswp/39/upd1/considerations-for-achieving-crypto-agility/final) | Considerations for Achieving Crypto Agility: Strategies and Practices | Final, 2026-06-29 |

## NIST standardisation work in progress

The three FIPS publications listed above are the initial PQC standards finalised in August 2024. NIST continues work on additional algorithms. The status of work in progress should not be confused with a final standard.

- **FIPS 206:** NIST has selected the Falcon signature algorithm for a further standard, FIPS 206. The NIST standardisation page listed FIPS 206 as in development when checked on 2026-11-30.
- **HQC:** NIST selected HQC for standardisation on 2025-03-11 as an additional key-encapsulation mechanism. Its selection for standardisation is not the same as publication of a final FIPS.
- **Additional digital signatures:** NIST IR 8610, finalised on 2026-05-14, reports that nine candidates were selected for a third round of evaluation. NIST updated its notice on 2026-07-29 to record that the HAWK development team had withdrawn its candidate following a reported mathematical vulnerability. Check the current NIST candidate information before describing the number of active candidates. These schemes remain candidates, not approved final standards.

Use final published standards and applicable protocol profiles for implementation decisions. Monitor the [NIST PQC standardisation process](https://csrc.nist.gov/Projects/post-quantum-cryptography/post-quantum-cryptography-standardization) for status changes.

## NIST programme resources

- [NIST Post-Quantum Cryptography project](https://csrc.nist.gov/projects/post-quantum-cryptography)
- [NIST PQC publications](https://csrc.nist.gov/Projects/Post-Quantum-Cryptography/publications)
- [NIST update on the third round of additional digital signature candidates](https://www.nist.gov/news-events/news/2026/05/nine-candidates-advance-third-round-additional-digital-signatures-pqc)
- [NIST NCCoE Migration to PQC FAQ](https://pages.nist.gov/nccoe-migration-post-quantum-cryptography/)
- [NIST Cryptographic Standards and Guidelines](https://csrc.nist.gov/Projects/cryptographic-standards-and-guidelines)
- [NIST Cybersecurity Framework](https://www.nist.gov/cyberframework)

## Cryptographic Bill of Materials and supply-chain references

- [ECMA-424, CycloneDX Bill of Materials Specification](https://ecma-international.org/publications-and-standards/standards/ecma-424/), second edition, December 2025. It specifies CycloneDX v1.7 and includes modelling for cryptographic artefacts and dependencies.
- [CycloneDX Cryptography Registry](https://cyclonedx.org/registry/cryptography/), introduced in CycloneDX v1.7, provides machine-readable definitions for cryptographic algorithm families and elliptic curves.

The CSV supplied in the Post-Quantum Cryptography Readiness Toolkit is a simplified human-readable worksheet. It is not a CycloneDX JSON BOM and does not claim conformance with ECMA-424.

## UAE national and Dubai-level references

- [UAE National Encryption Policy, Official UAE Government Portal](https://u.ae/en/about-the-uae/strategies-initiatives-and-awards/policies/cyber-activities/National-Encryption-Policy). The portal page states that it was updated on 2026-07-02.
- [UAE approval of the National Encryption Policy and issuance of its executive regulation, Emirates News Agency, 2025-11-27](https://www.wam.ae/en/article/15w563h-uae-announces-approval-national-encryption-policy).
- [UAE Cyber Security Council and QuantumGate Crypto Discovery Tool announcement, Abu Dhabi Media Office, 2026-05-22](https://www.mediaoffice.abudhabi/en/security/uae-cybersecurity-council-partners-with-quantumgate-to-launch-crypto-discovery-tool/).
- [DESC announcement of its Post-Quantum Cryptography Guideline, 2025-05-06](https://www.desc.gov.ae/news-post/dubai-electronic-security-center-launches-new-innovative-projects-at-gisec-global-2025/).
- [Dubai Law No. 15 of 2024 concerning the Dubai Electronic Security Centre](https://dlp.dubai.gov.ae/Legislation%20Reference/2024/Law%20No.%20%2815%29%20of%202024%20Concerning%20the%20Dubai%20Electronic%20Security%20Centre.html).

These are source references, not a legal applicability determination. Organisations should confirm which policy, law, standard or direction applies to their own legal entity and activities.

## Other technical resources

- [IETF RFC Editor](https://www.rfc-editor.org/)
- [ETSI TC CYBER, Quantum-Safe Cryptography activities and standards](https://www.etsi.org/technical-groups/cyber/?id=2325). This page identifies ETSI's current quantum-safe cryptography work and links to published deliverables.
- [ETSI TR 104 016, A Repeatable Framework for Quantum-Safe Migrations](https://www.etsi.org/deliver/etsi_tr/104000_104099/104016/01.01.01_60/tr_104016v010101p.pdf), version 1.1.1, October 2024.
- [Open Quantum Safe](https://openquantumsafe.org/)

Open-source research projects can be useful for technical learning. Their inclusion does not establish production suitability or assurance.

## Notes for readers

NIST IR 8547 provides NIST's approach to transitioning from quantum-vulnerable cryptographic standards. Its requirements and timelines should not be assumed to apply as legal obligations to every organisation or jurisdiction.

The NIST FIPS 203 page includes a planning note dated 2025-11-17 about an issue that will be corrected in a future update or revision. The FIPS 204 page includes a planning note dated 2026-07-31 referring to minor issues that will be corrected in a future update or revision. Review the current errata material linked from each publication page before implementation decisions.

The NIST migration FAQ was last updated on 2026-11-05 when this reference list was checked.

**Last checked:** 2026-11-30

**Author:** Santosh Pillai  
**Website:** https://santoshpillai.com  
**LinkedIn:** https://www.linkedin.com/in/santhoshk1/
