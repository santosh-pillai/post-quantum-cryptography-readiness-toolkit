# Enterprise PQC Reference Architecture

## Purpose

This reference architecture provides a vendor-neutral structure for enterprise PQC readiness and migration. It is a planning aid, not a product design or a production cryptographic specification.

## Conceptual model

```mermaid
flowchart TB
    B[Business services and data owners]
    G[Governance, risk and architecture]
    I[Cryptographic inventory and dependency map]
    P[Approved standards and profiles]
    A[Applications and APIs]
    N[Network protocols and secure transport]
    K[PKI, HSM, KMS and key lifecycle]
    C[Cloud and managed services]
    T[Third-party suppliers]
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

## Architecture layers

### Business and information context

Identify business services, information classes, confidentiality periods, integrity requirements, retention and sector obligations. This information provides context for prioritising cryptographic dependencies.

### Cryptographic inventory

Record algorithm, purpose, protocol, parameters, implementation, product version, owner, supplier, data flow and evidence. Link inventory entries to business services and technology owners.

### Standards and profile governance

Maintain approved standards and protocol profiles, parameter choices, exceptions and deprecation decisions. Reference authoritative publications and verify their current status.

### Technology domains

Review the relevant use of cryptography across:
- Applications, APIs, SDKs and software supply chains.
- TLS, SSH, VPN and other network protocols.
- Identity, authentication and machine identity.
- PKI, certificates, signatures and trust stores.
- HSM, KMS, TPM and key management.
- Cloud, SaaS, managed services and suppliers.
- Storage, backup, archives and signed records.
- OT, IoT and embedded systems where relevant.

### Validation and operations

Test interoperability, performance, failure handling, fallback, downgrade protection, logging, capacity, recovery and operational support before making production changes.

## Architecture decision record

For each material change, record the decision identifier, date, owner, approver, business service, use case, current cryptographic mechanism, target standard, protocol profile, selected design, alternatives, product and version constraints, test evidence, key and certificate impacts, failure handling, assumptions and residual risks.

## Design review questions

- Is the cryptographic purpose understood?
- Is the target standard final and applicable?
- Are both ends of the protocol or workflow compatible?
- Are supplier claims supported by evidence for the actual product and version?
- Are keys, certificates and trust stores covered end to end?
- Does the design avoid proprietary algorithms and custom protocol constructions?
- Are monitoring and operational support adequate?
- Have failure, fallback and downgrade paths been reviewed?
- Can changes be made through a controlled process?
- Are exceptions documented and owned?

## Limitations

This architecture does not specify a production protocol, prescribe a hybrid combiner, certify a product or guarantee that a system is quantum-safe. Product-specific design, implementation review and testing remain necessary.

**Author:** Santosh Pillai  
**Website:** https://santoshpillai.com  
**LinkedIn:** https://www.linkedin.com/in/santhoshk1/
