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

Use the [cryptographic inventory CSV](cryptographic-inventory.csv) as the enterprise-level starting point.

## 6. Cryptographic Bill of Materials (CBOM)

A Cryptographic Bill of Materials is a structured record of cryptographic components and their dependencies. It can provide a more detailed view than a service-level inventory, particularly where applications, libraries, protocols and hardware depend on multiple cryptographic components.

For interoperable, machine-readable component records, organisations should review [CycloneDX v1.7, specified in ECMA-424](https://ecma-international.org/publications-and-standards/standards/ecma-424/). The second edition of ECMA-424 was published in December 2025 and includes modelling for cryptographic artefacts and dependencies. The [CycloneDX Cryptography Registry](https://cyclonedx.org/registry/cryptography/) provides machine-readable definitions for algorithm families and elliptic curves.

The CBOM CSV supplied with the Post-Quantum Cryptography Readiness Toolkit is a lightweight manual worksheet. It is not a CycloneDX JSON BOM, does not implement the ECMA-424 schema and should not be described as a conformant exchange file. Use it for initial documentation where a simple spreadsheet is appropriate. Use the relevant formal specification when machine-readable exchange and interoperability are required.

A useful component-level record may identify:
- The application, service or parent component that depends on the cryptographic component.
- The component name, type, version and supplier.
- The cryptographic algorithm, parameters and function.
- The protocol or standard profile in which it is used.
- The source, package, module, device, service or configuration location.
- The relationship to other components, such as uses, includes, calls, relies on or is provided by.
- The discovery method, evidence source, date and confidence.
- The accountable owner and review status.

Use the [CBOM template](cryptographic-bom-template.csv) to record component-level information. Link its Parent_Asset_ID to the relevant Asset_ID in the main cryptographic inventory wherever practical. Use stable identifiers so that dependencies can be traced across application, infrastructure and supplier records.

Do not treat a CBOM as proof that discovery is complete. Its coverage depends on the sources examined, the visibility available and the validation performed by technical owners. Record limitations and unknowns explicitly.

## 7. Include long-lived sensitive information

Work with data owners to identify information that must remain confidential for a long period. Consider archives, backups, replicated datasets, regulated records, intellectual property and information handled by external providers.

Do not assume that the data retention period and confidentiality lifetime are always the same. Ask the data owner to explain how long the information would remain sensitive if disclosed.

Use the [critical information register](critical-information-register.csv) to record this context.

## 8. Validate the entries

For material dependencies, confirm:
- The system and product version are correct.
- The algorithm is actually used in the stated context.
- The cryptographic purpose is understood.
- The owner and supplier are identified.
- The evidence is current and relevant.
- The component relationship and parent asset are clear where a CBOM record is used.
- Any missing information is recorded as an open item.

Evidence confidence can be described as Verified, Corroborated, Declared or Unknown.

## 9. Keep risk separate from migration complexity

The inventory should support distinct assessments.

Cryptographic risk considers sensitivity, confidentiality lifetime, business impact, cryptographic purpose and exposure. Confidentiality exposure and signature or trust exposure should be considered separately where relevant.

Migration complexity considers product support, architecture dependencies, supplier readiness, hardware, interoperability, performance and system lifecycle.

A difficult migration does not make the underlying risk lower.

## 10. Protect the inventory

A completed inventory may reveal sensitive architecture and technology information. Store it in an approved internal repository, restrict access and apply the organisation's data classification and retention rules. Never store private keys, passwords, tokens or secret material in the inventory.

## 11. Maintain the inventory

Update records when applications, suppliers, protocols, infrastructure, certificates or cryptographic configurations change. Assign review dates to important records. Report coverage and confidence rather than claiming completeness without evidence.

**Author:** Santosh Pillai  
**Website:** https://santoshpillai.com  
**LinkedIn:** https://www.linkedin.com/in/santhoshk1/
