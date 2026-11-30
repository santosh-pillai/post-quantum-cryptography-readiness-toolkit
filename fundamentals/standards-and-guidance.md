# PQC Standards and Guidance

This page is a starting point for standards research. The issuing organisations remain authoritative. Read the relevant publication and check its current status, errata and revisions before using it in a design or organisational policy.

## NIST standards

| Publication | What it covers | Organisational relevance |
|---|---|---|
| [FIPS 203](https://csrc.nist.gov/pubs/fips/203/final) | ML-KEM key-encapsulation mechanism | Key establishment and shared secret generation |
| [FIPS 204](https://csrc.nist.gov/pubs/fips/204/final) | ML-DSA digital signatures | Digital signature creation and verification |
| [FIPS 205](https://csrc.nist.gov/pubs/fips/205/final) | SLH-DSA stateless hash-based signatures | Digital signature use cases and implementation trade-offs |
| [SP 800-227](https://csrc.nist.gov/pubs/sp/800/227/final) | Recommendations for key-encapsulation mechanisms | Secure use and implementation considerations for KEMs |
| [IR 8547](https://csrc.nist.gov/pubs/ir/8547/final) | Transition to Post-Quantum Cryptography Standards | NIST's approach to replacing quantum-vulnerable standards |
| [CSWP 39upd1](https://csrc.nist.gov/pubs/cswp/39/upd1/considerations-for-achieving-crypto-agility/final) | Strategies and practices for cryptographic agility | Planning for controlled changes to cryptographic algorithms and implementations |

FIPS 203, FIPS 204 and FIPS 205 were published on 2024-08-13. SP 800-227 was published on 2025-09-18. CSWP 39upd1 was finalised on 2026-06-29. IR 8547 was finalised on 2026-10-27.

## How to interpret these standards

ML-KEM is used to establish shared secret material. The resulting secret can be used with symmetric cryptography for encryption and authentication.

ML-DSA and SLH-DSA are signature standards. They are not interchangeable with a key-encapsulation mechanism.

Algorithm selection depends on the use case, applicable protocol profile, product support, implementation assurance, key management, performance and interoperability. A standards mapping alone does not establish that a product is suitable.

## Additional NIST standardisation work

The three FIPS publications above are NIST's initial PQC standards. NIST continues work on additional algorithms. Their selection or evaluation status should not be confused with final publication.

- **FIPS 206:** NIST has selected the Falcon signature algorithm for FIPS 206. The NIST standardisation page listed FIPS 206 as in development when this page was checked on 2026-11-30.
- **HQC:** NIST selected HQC for standardisation on 2025-03-11 as an additional key-encapsulation mechanism. Selection for standardisation does not mean that a final FIPS has been published.
- **Additional digital signatures:** NIST IR 8610, finalised on 2026-05-14, reports that nine candidates were selected for a third round of evaluation. NIST updated its notice on 2026-07-29 to record that the HAWK development team had withdrawn its candidate following a reported mathematical vulnerability. Check the current NIST candidate information before describing the number of active candidates. These schemes remain candidates, not final standards.

For current status, refer to the [NIST PQC standardisation process](https://csrc.nist.gov/Projects/post-quantum-cryptography/post-quantum-cryptography-standardization), [NIST IR 8610](https://csrc.nist.gov/pubs/ir/8610/final) and [NIST's update on the third round of additional digital signature candidates](https://www.nist.gov/news-events/news/2026/05/nine-candidates-advance-third-round-additional-digital-signatures-pqc).

## NIST transition planning milestones

NIST IR 8547 describes NIST's transition approach for quantum-vulnerable public-key cryptography under NIST standards and guidelines. Its schedule includes the following milestones:

| Milestone | Timing in NIST IR 8547 |
|---|---|
| Deprecation of quantum-vulnerable public-key algorithms under NIST standards and guidelines | After 2030 |
| Disallowance of those algorithms under NIST standards and guidelines | After 2035 |

The report also describes earlier transition dates for specific US federal systems. High-value assets and high-impact systems covered by the relevant federal directives are to transition to post-quantum key establishment by 31 December 2030 and digital signatures by 31 December 2031.

These federal milestones are not universal legal deadlines for private-sector organisations or entities in other jurisdictions. Applicability depends on the relevant law, policy, regulator, contract and organisational designation. Use the dates as a planning reference only where they are not directly binding.

## Important publication notes

The NIST FIPS 203 page includes a planning note dated 2025-11-17 about an issue identified for a future update or revision. The FIPS 204 page includes a planning note dated 2026-07-31 referring to minor issues that will be corrected in a future update or revision. Review the errata material linked from each publication page before making implementation decisions.

NIST IR 8547 is NIST's transition approach. Its relevance to a particular organisation depends on jurisdiction, sector, contracts and applicable policy. Do not treat a US federal requirement as a universal legal requirement.

## Other useful references

- [NIST PQC publications](https://csrc.nist.gov/Projects/Post-Quantum-Cryptography/publications)
- [NIST NCCoE migration FAQ](https://pages.nist.gov/nccoe-migration-post-quantum-cryptography/)
- [NIST cryptographic standards and guidelines](https://csrc.nist.gov/Projects/cryptographic-standards-and-guidelines)
- [NIST Cybersecurity Framework](https://www.nist.gov/cyberframework)
- [IETF RFC Editor](https://www.rfc-editor.org/)
- [ETSI TC CYBER, Quantum-Safe Cryptography activities and standards](https://www.etsi.org/technical-groups/cyber/?id=2325)
- [ETSI TR 104 016, A Repeatable Framework for Quantum-Safe Migrations](https://www.etsi.org/deliver/etsi_tr/104000_104099/104016/01.01.01_60/tr_104016v010101p.pdf)
- [Open Quantum Safe](https://openquantumsafe.org/)

Open-source research projects can support learning and experimentation. Their inclusion does not establish production suitability or assurance.

## Maintaining a standards register

For each reference, record the publication identifier, issuing body, status, publication date, date checked, relevant section, impacted service, applicability decision, owner and next review date.

Distinguish final standards from drafts and proposals. Do not copy a deadline or migration requirement into policy without confirming its scope and applicability.

**Last checked:** 2026-11-30

**Author:** Santosh Pillai  
**Website:** https://santoshpillai.com  
**LinkedIn:** https://www.linkedin.com/in/santhoshk1/
