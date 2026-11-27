# Enterprise PQC Architecture

## Purpose

This reference provides a structure for reviewing enterprise architecture as part of post-quantum cryptography readiness and migration. It is vendor-neutral and does not prescribe a production design or cryptographic protocol.

## Conceptual view

```mermaid
flowchart TB
    B[Business services and data owners]
    G[Governance, risk and architecture]
    I[Cryptographic inventory and dependencies]
    P[Approved standards and profiles]
    A[Applications and APIs]
    N[Network protocols and secure transport]
    K[PKI, HSM, KMS and key lifecycle]
    C[Cloud and managed services]
    T[Suppliers and third parties]
    V[Interoperability and performance testing]
    O[Operations, monitoring and change]
    B --> G
    G --> I
    I --> P
    P --> A
    P --> N
    P --> K
    P --> C
    P --> T
    A --> V
    N --> V
    K --> V
    C --> V
    T --> V
    V --> O
    O --> I
```

## Architecture areas

### Business and information context

Identify business services, information classes, confidentiality periods, integrity requirements, retention requirements and sector obligations. This context helps determine which cryptographic dependencies need earlier attention.

### Cryptographic inventory

Record the cryptographic purpose, algorithm, parameters, protocol, implementation, product version, business owner, technical owner, supplier and evidence. Link each entry to its business service and technology dependencies.

### Standards and profile governance

Maintain approved standards, protocol profiles, parameters, exceptions and deprecation decisions. Reference authoritative publications and check their current status.

### Technology domains

Review cryptographic use across:
- Applications, APIs, SDKs and software supply chains.
- TLS, SSH, VPN and other network protocols.
- Identity, authentication and machine identity.
- PKI, certificates, signatures and trust stores.
- HSM, KMS, TPM and key management.
- Cloud, SaaS, managed services and suppliers.
- Storage, backup, archives and signed records.
- OT, IoT and embedded systems where relevant.

### Validation and operations

Test interoperability, performance, failure handling, fallback, downgrade protection, logging, capacity, recovery and operational support before production changes.

## Architecture decision record

For each material change, record:
- Decision identifier, date, owner and approver.
- Business service and use case.
- Existing cryptographic mechanism and purpose.
- Target standard and protocol profile.
- Selected design and alternatives considered.
- Product, version, region and configuration constraints.
- Interoperability and performance evidence.
- Key and certificate impacts.
- Failure handling, fallback and rollback.
- Assumptions, exceptions and residual risk.
- Review date and triggering events.

## Design review questions

- Is the cryptographic purpose understood?
- Is the target standard final and applicable?
- Are both ends of a protocol or workflow compatible?
- Are product claims supported by evidence for the version in use?
- Are keys, certificates and trust stores covered end to end?
- Does the design avoid proprietary algorithms and custom protocol constructions?
- Are monitoring and operational support adequate?
- Have failure and downgrade paths been reviewed?
- Can changes be made through a controlled process?
- Are exceptions documented and owned?

This reference is not a product certification or guarantee of security. Product-specific design, implementation review and testing remain necessary.

**Author:** Santosh Pillai  
**Website:** https://santoshpillai.com  
**LinkedIn:** https://www.linkedin.com/in/santhoshk1/
