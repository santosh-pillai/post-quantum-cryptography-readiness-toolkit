# Cryptographic Inventory Guide

## Purpose

A cryptographic inventory records where cryptography is used across an organisation and how those implementations support business services. It provides the evidence needed to assess cryptographic exposure, identify dependencies and plan a transition to post-quantum cryptography.

The inventory should be maintained as part of technology and security governance. It should not be treated as a one-time spreadsheet exercise.

## 1. Define the scope

Begin with business services and technology environments that are important to the organisation. Include:
- Business applications, websites, APIs and digital services.
- Servers, endpoints, databases, middleware and network infrastructure.
- Cloud workloads, SaaS products and managed services.
- Software libraries, SDKs and cryptographic frameworks.
- PKI, certificates, public keys and trust stores.
- HSM, KMS, TPM and other key-management services.
- Identity, authentication, digital signatures and code signing.
- Backups, archives, disaster recovery and long-term storage.
- Payment processors, external APIs and third-party integrations.
- OT, IoT and embedded systems where relevant.

Record exclusions and their rationale. A partial inventory should be described honestly.

## 2. Establish ownership

Assign a business owner and technical owner to material entries. Security teams can define the assessment process, but system owners and suppliers are usually needed to confirm how cryptography is actually used.

## 3. Identify cryptographic use

Review architecture diagrams, product configuration, platform settings, source code and software dependencies, certificates, key-management services, supplier documentation and interviews with technical owners.

Consider the following protocols and functions:
- TLS and mutual TLS.
- SSH.
- VPN and IPsec.
- Identity federation and authentication.
- Application and API cryptography.
- Code and firmware signing.
- Document and transaction signing.
- Database, file and backup encryption.
- HSM and KMS operations.

A perimeter scan can provide useful information about exposed services, but it cannot establish complete internal or application-level coverage.

## 4. Record the purpose

For each cryptographic dependency, identify whether it is used for:
- Key establishment or key transport.
- Bulk data encryption.
- Digital signatures.
- Authentication or identity.
- Integrity and message authentication.
- Certificate validation and trust.
- Code, firmware or document signing.

The purpose matters. ML-KEM, for example, is a key-encapsulation mechanism. ML-DSA and SLH-DSA are digital-signature algorithms.

## 5. Minimum inventory fields

| Field | Description |
|---|---|
| Asset ID | Unique identifier |
| Business service | Service supported by the asset |
| Application or component | System, product or technology |
| Owner | Business and technical contact |
| Environment | On-premises, cloud, SaaS, endpoint or other |
| Protocol | TLS, SSH, IPsec, API or other |
| Algorithm and parameters | Actual configured or implemented mechanism, where known |
| Cryptographic purpose | Key establishment, signature, encryption, authentication or other |
| Implementation | Library, product, module or service |
| Data context | Classification and confidentiality lifetime |
| Third-party dependency | Supplier and product details |
| Evidence | Source, date and confidence |
| Status | Verified, declared, unknown or under review |
| Action | Required follow-up and owner |

Use the [cryptographic inventory CSV](cryptographic-inventory.csv) as a starting point.

## 6. Include long-lived sensitive information

Work with data owners to identify information that must remain confidential for a long period. Consider archives, backups, replicated datasets, regulated records, intellectual property and information handled by external providers.

Do not assume that the data retention period and confidentiality lifetime are always the same. Ask the data owner to explain how long the information would remain sensitive if disclosed.

Use the [critical information register](critical-information-register.csv) to record this context.

## 7. Validate the entries

For material dependencies, confirm:
- The system and product version are correct.
- The algorithm is actually used in the stated context.
- The cryptographic purpose is understood.
- The owner and supplier are identified.
- The evidence is current and relevant.
- Any missing information is recorded as an open item.

Evidence confidence can be described as Verified, Corroborated, Declared or Unknown.

## 8. Keep risk separate from migration complexity

The inventory should support two related but distinct assessments.

Cryptographic risk considers sensitivity, confidentiality lifetime, business impact, cryptographic purpose and exposure.

Migration complexity considers product support, architecture dependencies, supplier readiness, hardware, interoperability, performance and system lifecycle.

A difficult migration does not make the underlying risk lower.

## 9. Protect the inventory

A completed inventory may reveal sensitive architecture and technology information. Store it in an approved internal repository, restrict access and apply the organisation's data classification and retention rules. Never store private keys, passwords, tokens or secret material in the inventory.

## 10. Maintain the inventory

Update records when applications, suppliers, protocols, infrastructure, certificates or cryptographic configurations change. Assign review dates to important records. Report coverage and confidence rather than claiming completeness without evidence.

**Author:** Santosh Pillai  
**Website:** https://santoshpillai.com  
**LinkedIn:** https://www.linkedin.com/in/santhoshk1/
