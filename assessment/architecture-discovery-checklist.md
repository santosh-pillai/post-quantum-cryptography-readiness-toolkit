# PQC Architecture Discovery Checklist

Use this checklist during architecture reviews, interviews and document reviews. It is not an automated discovery tool.

## Business services and data
- [ ] Identify critical business services and the information flows that support them.
- [ ] Record data classification, confidentiality period, retention and archival requirements.
- [ ] Identify external counterparties, trust boundaries and internet-facing interfaces.
- [ ] Identify information that is signed, encrypted, authenticated or integrity protected.

## Network and transport
- [ ] TLS endpoints, server certificates, mutual TLS, API gateways and load balancers.
- [ ] SSH clients, servers, host keys and key exchange settings.
- [ ] VPN, IPsec, remote access and site-to-site connections.
- [ ] Service mesh and internal service-to-service communication.
- [ ] Secure email, file transfer and partner connectivity.
- [ ] Protocol termination points, proxies and network security appliances.

## Identity and trust
- [ ] Certificate authorities, intermediate authorities and root trust stores.
- [ ] User, device, service and workload identity.
- [ ] Federation and authentication protocols.
- [ ] Digital signatures and document signing.
- [ ] Code signing and firmware update signing.
- [ ] HSMs, KMS, TPMs, smart cards and secure elements.
- [ ] Certificate renewal, revocation and archival validation.

## Applications and software
- [ ] Cryptographic libraries, SDKs, frameworks and language runtimes.
- [ ] Algorithms and parameters configured in source code.
- [ ] Signed packages, containers, firmware and software updates.
- [ ] Mobile, desktop, browser and embedded applications.
- [ ] Database drivers, message queues, middleware and API clients.
- [ ] Data formats or protocols that embed cryptographic assumptions.

## Cloud and managed services
- [ ] Cloud load balancers, API services, ingress and egress.
- [ ] Identity services, KMS, HSM and secrets management.
- [ ] SaaS services that terminate or initiate encrypted connections.
- [ ] Backup, archive, replication and disaster recovery services.
- [ ] Service-specific version, region, SKU and configuration dependencies.
- [ ] Provider-managed and customer-managed responsibilities.

## Platforms and specialised environments
- [ ] Operating systems, hypervisors, network devices and security appliances.
- [ ] Databases, storage, backup and long-term archives.
- [ ] OT, IoT, medical or embedded systems where in scope.
- [ ] Firmware update and remote maintenance methods.
- [ ] Hardware lifecycle and replacement constraints.

## Evidence and ownership
- [ ] Identify the asset owner and technical custodian.
- [ ] Record the cryptographic purpose and protocol.
- [ ] Capture algorithm, parameters and implementation details where known.
- [ ] Record product version, region and configuration where relevant.
- [ ] Record the evidence source, evidence date and confidence.
- [ ] Identify supplier dependencies and unresolved questions.
- [ ] Do not copy private keys, passwords, tokens or other secrets into the inventory.

## Discovery completion

Discovery for a defined scope should not be closed until the boundaries and exclusions are documented, material records have owners, coverage limitations are understood and critical unknowns have assigned follow-up actions.

**Author:** Santosh Pillai  
**Website:** https://santoshpillai.com  
**LinkedIn:** https://www.linkedin.com/in/santhoshk1/
