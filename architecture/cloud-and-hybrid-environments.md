# PQC Considerations for Cloud and Hybrid Environments

## Purpose

Cloud and hybrid environments involve shared cryptographic responsibilities. A customer may control application settings while a provider controls network edges, managed services, hardware, key-management infrastructure or service implementations.

This guide helps teams identify those responsibilities and request evidence. It does not make claims about the current PQC support of any particular provider.

## Understand the responsibility boundary

For each cloud or hosted service, establish:
- Who selects and configures cryptographic algorithms?
- Where does TLS or another protocol terminate?
- Which party generates, stores and uses keys?
- Who controls certificates, trust stores, rotation and revocation?
- Which components are provider-managed?
- Which product, SKU, region and version are in use?
- Are subcontractors or other underlying services involved?
- What evidence can the provider supply?

## Areas to review

### Network and service edge

Review load balancers, API gateways, reverse proxies, content delivery networks, web application firewalls, service mesh, VPN gateways, site-to-site links and private connectivity.

### Identity and trust

Review identity federation, workload identity, service certificates, mutual TLS, machine identity, certificate management and trust stores.

### Key management and hardware

Review KMS, HSM, customer-managed keys, provider-managed keys, key backup, recovery, rotation and destruction. Confirm hardware and firmware support.

### Applications and data

Review cryptographic libraries, runtimes, containers, managed databases, storage, backups, replication, archives, software signing and data export.

## Questions for providers

1. Which PQC standards or protocol profiles are supported today?
2. Which services, product versions, regions and configurations are covered?
3. Is support generally available, in preview or on a roadmap?
4. Does support apply to provider-managed connections, customer endpoints or both?
5. Which client libraries, operating systems and configurations are required?
6. Is a hybrid mode used? If so, which published profile defines it?
7. What are the performance, size and interoperability impacts?
8. How are downgrade, fallback, logging and troubleshooting handled?
9. What changes are needed for KMS, HSM, certificates and trust stores?
10. What migration support and end-of-life commitments are available?

## Hybrid environments

Map every cryptographic termination point across on-premises infrastructure, cloud, SaaS and partner connectivity. Consider user-to-edge, edge-to-service, service-to-service, cloud-to-cloud and cloud-to-on-premises paths.

A secure tunnel between two sites does not cover every use case. Application signatures, device identity, software updates, stored data and third-party processing may have separate cryptographic dependencies.

## Procurement and architecture controls

Include cryptographic agility and PQC requirements in cloud architecture standards, SaaS procurement, managed service agreements, supplier questionnaires, product lifecycle reviews and architecture approval processes.

Record supplier evidence by product, version, region, configuration, publication date, support status and customer prerequisites. Do not infer support from a general corporate announcement.

**Author:** Santosh Pillai  
**Website:** https://santoshpillai.com  
**LinkedIn:** https://www.linkedin.com/in/santhoshk1/
