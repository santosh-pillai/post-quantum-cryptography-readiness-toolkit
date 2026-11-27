# Post-Quantum Cryptography: A Practical Introduction

Post-quantum cryptography (PQC) refers to cryptographic algorithms designed to resist attacks from both classical computers and cryptographically relevant quantum computers. These algorithms run on conventional computers. They do not require a quantum computer to be used.

PQC is different from quantum key distribution. Quantum key distribution uses quantum communication methods and has different infrastructure and operational requirements. PQC is based on mathematical algorithms that can be implemented in conventional software and hardware.

## Why organisations should prepare

A sufficiently capable, fault-tolerant quantum computer could undermine important forms of public-key cryptography that are widely used today. The main concern is not limited to a future date when such a computer might become available. Information captured now could remain valuable for years. An adversary may store encrypted information today and attempt to decrypt it later. This is commonly called harvest now, decrypt later.

Organisations should therefore understand where cryptography is used, what information it protects, how long that information needs protection and which services or suppliers are involved. Migration can take time because cryptography is built into applications, protocols, certificates, devices, products and business processes.

## What may be affected

| Cryptographic use | Quantum-related consideration | Assessment focus |
|---|---|---|
| RSA encryption and signatures | Shor's algorithm threatens the underlying integer factorisation problem | Identify the purpose, protocols, key lifecycle and dependencies |
| Finite-field Diffie-Hellman | Shor's algorithm threatens the underlying discrete logarithm problem | Identify key-establishment use and protocol dependencies |
| Elliptic-curve Diffie-Hellman | Shor's algorithm threatens the underlying discrete logarithm problem | Identify where shared secrets are established |
| ECDSA and other elliptic-curve signatures | Shor's algorithm threatens the underlying discrete logarithm problem | Identify signing, verification, PKI and trust dependencies |
| Symmetric encryption | Grover's algorithm affects the theoretical cost of exhaustive search | Review security strength and key sizes against applicable guidance |
| Hash functions | Quantum search can affect generic preimage-search complexity | Review output length, use case and applicable security guidance |

This table is an introduction, not a complete risk assessment. The algorithm, parameters, purpose, implementation and protocol all matter.

## NIST's initial PQC standards

NIST has published three initial post-quantum standards:

- **FIPS 203, ML-KEM:** a key-encapsulation mechanism used to establish shared secret material. It is not a general-purpose bulk data encryption algorithm.
- **FIPS 204, ML-DSA:** a digital-signature standard.
- **FIPS 205, SLH-DSA:** a stateless hash-based digital-signature standard.

NIST also published SP 800-227 with recommendations for key-encapsulation mechanisms and IR 8547 with its approach to transitioning from quantum-vulnerable cryptographic standards. Refer to the [standards reference](standards-reference.md) for the authoritative publications.

## Where to look in an organisation

Cryptographic use is not limited to perimeter network connections. Consider:

- Websites, APIs, TLS and mutual TLS.
- VPN, IPsec, SSH and remote access.
- Identity, federation, authentication and device identity.
- Certificate authorities, certificates and trust stores.
- Applications, SDKs, libraries and software frameworks.
- Code signing, firmware updates and document signing.
- HSMs, KMS, TPMs and other key-management services.
- Databases, backups, archives and data transfer.
- Cloud platforms, SaaS, managed services and external suppliers.
- Embedded devices, IoT and operational technology where relevant.

## How to prioritise

Start with business information and services. Consider the sensitivity of the information, how long it must remain confidential, the impact of exposure, the cryptographic purpose, external exposure and the time needed to replace the affected technology.

Keep cryptographic risk separate from migration complexity. A difficult migration does not make the underlying exposure lower. It changes the planning, resourcing and sequencing required.

Unknown information should be recorded as a gap. It should not be treated as evidence that a system is safe or low risk.

## Common misunderstandings

- PQC does not require quantum computers. The algorithms run on conventional systems.
- Not every cryptographic mechanism needs to be replaced in the same way or at the same time.
- A perimeter TLS check cannot identify every cryptographic dependency inside applications, internal systems or third-party services.
- A supplier roadmap does not prove that a capability is available in a particular product version or region.
- Hybrid cryptography is not automatically safe. Use an established protocol profile and test its implementation.
- A readiness score is not a certification or a guarantee of security.

## Recommended first steps

1. Assign an accountable programme owner.
2. Identify critical business services and long-lived sensitive information.
3. Build an initial cryptographic inventory.
4. Validate important entries with system owners and suppliers.
5. Identify evidence gaps and prioritise further discovery.
6. Agree a migration approach based on current standards and product support.
7. Include PQC considerations in architecture, procurement and technology lifecycle processes.

## Primary references

- [NIST Post-Quantum Cryptography project](https://csrc.nist.gov/projects/post-quantum-cryptography)
- [NIST IR 8547](https://csrc.nist.gov/pubs/ir/8547/final)
- [NIST FIPS 203](https://csrc.nist.gov/pubs/fips/203/final)
- [NIST FIPS 204](https://csrc.nist.gov/pubs/fips/204/final)
- [NIST FIPS 205](https://csrc.nist.gov/pubs/fips/205/final)

**Author:** Santosh Pillai  
**Website:** https://santoshpillai.com  
**LinkedIn:** https://www.linkedin.com/in/santhoshk1/
