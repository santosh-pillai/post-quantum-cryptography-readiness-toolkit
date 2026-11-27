# Post-Quantum Cryptography: An Overview for Security Teams

## What is post-quantum cryptography?

Post-quantum cryptography (PQC) refers to cryptographic algorithms designed to resist attacks from both conventional computers and cryptographically relevant quantum computers. These algorithms run on conventional computing systems. They do not require a quantum computer.

PQC is different from quantum key distribution. Quantum key distribution uses quantum communication methods and has separate infrastructure and operational requirements. PQC is based on mathematical algorithms that can be implemented in existing types of computing platforms.

## Why organisations should prepare

A sufficiently capable, fault-tolerant quantum computer could undermine some of the public-key cryptography used to protect communications, identity, software and digital records today.

One concern is that encrypted information could be collected now and retained for future decryption. This is often called harvest now, decrypt later. It is relevant when information must remain confidential for many years.

Migration also takes time. Cryptographic functions are built into applications, protocols, certificates, hardware, devices, software libraries, cloud services and supplier products. Organisations need to understand these dependencies before deciding what to change.

## Which cryptographic mechanisms are affected?

| Mechanism | Quantum-related concern | What to identify |
|---|---|---|
| RSA | Shor's algorithm threatens the integer factorisation problem | Encryption, key transport, signatures and certificates |
| Finite-field Diffie-Hellman | Shor's algorithm threatens the discrete logarithm problem | Key establishment in protocols and applications |
| Elliptic-curve Diffie-Hellman | Shor's algorithm threatens the elliptic-curve discrete logarithm problem | Shared-secret establishment |
| ECDSA and related elliptic-curve signatures | Shor's algorithm threatens signature security | Authentication, signing, certificates and trust |
| Symmetric encryption | Grover's algorithm changes the theoretical cost of exhaustive search | Key sizes and security strength under current guidance |
| Hash functions | Quantum search can affect generic preimage-search complexity | Output length and the function's role |

This is a starting point, not a complete risk assessment. The actual use, parameters, implementation, protocol and data being protected all matter.

## NIST's first three PQC standards

NIST has published three initial standards:

- **ML-KEM, FIPS 203:** a key-encapsulation mechanism used to establish shared secret material. It is not a bulk data encryption algorithm.
- **ML-DSA, FIPS 204:** a digital-signature standard.
- **SLH-DSA, FIPS 205:** a stateless hash-based digital-signature standard.

NIST has also published guidance on key-encapsulation mechanisms, cryptographic agility and transition planning. Refer to the [standards and guidance register](standards-and-guidance.md).

## Where cryptography is used

A useful assessment looks beyond public websites. Consider:
- TLS, mutual TLS, VPN, IPsec and SSH.
- Identity, federation, authentication and machine identity.
- Certificate authorities, certificates and trust stores.
- Applications, APIs, software libraries and SDKs.
- Code signing, firmware updates and document signing.
- HSM, KMS, TPM and other key-management services.
- Databases, backups, archives and data transfer.
- Cloud platforms, SaaS, managed services and supplier systems.
- Embedded devices, IoT and operational technology where relevant.

## What organisations should do first

Start by identifying critical services and information that needs long-term protection. Build an inventory of cryptographic use, confirm the purpose of each mechanism and identify the owner and supplier dependencies.

Prioritise work using data sensitivity, confidentiality lifetime, business impact and cryptographic exposure. Assess migration complexity separately. Unknown information should be recorded as a gap, not treated as evidence of low risk.

Do not assume that every cryptographic mechanism needs to be replaced in the same way or at the same time. Use current standards and tested product capabilities when planning changes.

## Common misunderstandings

**PQC requires quantum computers.** It does not. PQC algorithms run on conventional systems.

**A network scan proves readiness.** It does not. A limited scan cannot identify every internal application, library, certificate, device or supplier dependency.

**Every use of cryptography has the same level of risk.** It does not. Purpose, information lifetime, exposure and business impact matter.

**A vendor roadmap proves support.** It does not. Product, version, region, configuration and availability must be checked.

**Hybrid cryptography is always safer.** Not automatically. Use a reviewed protocol profile and test the actual implementation.

**A readiness score proves security.** It does not. A score is an assessment aid and should be read with the evidence, scope and limitations.

## Further reading

- [NIST Post-Quantum Cryptography project](https://csrc.nist.gov/projects/post-quantum-cryptography)
- [NIST IR 8547](https://csrc.nist.gov/pubs/ir/8547/final)
- [NIST migration FAQ](https://pages.nist.gov/nccoe-migration-post-quantum-cryptography/)
