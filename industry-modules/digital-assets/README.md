# Digital Assets and Blockchain PQC Readiness

## Purpose

This module extends the Post-Quantum Cryptography Readiness Toolkit to digital asset exchanges, custodians, wallet providers, tokenisation platforms, blockchain infrastructure operators and organisations that depend on public blockchain networks.

The module focuses on cryptographic dependencies that affect asset ownership, transaction authorisation, custody, consensus and cross-chain trust. It should be used alongside the main [Enterprise PQC Readiness Assessment](../../assessment/enterprise-readiness-assessment.md), [Cryptographic Inventory Guide](../../inventory/cryptographic-inventory-guide.md) and [Enterprise Migration Roadmap](../../migration/enterprise-migration-roadmap.md).

## Module resources

| Need | Resource |
|---|---|
| Assess business and technology exposure | [Digital Asset PQC Readiness Assessment](digital-asset-pqc-readiness.md) |
| Review wallets, signing and custody | [Wallet and Custody Assessment](wallet-and-custody-assessment.md) |
| Record blockchain cryptographic dependencies | [Blockchain Cryptographic Inventory](blockchain-cryptographic-inventory.csv) |
| Plan controlled migration activities | [Blockchain Migration Checklist](blockchain-migration-checklist.md) |

## Areas covered

- Wallet address and key models, private key custody and public key exposure.
- Transaction signing and verification.
- HSM, MultiSig, MPC and key-management arrangements.
- Smart contracts and application-level signature dependencies.
- Consensus, validator and protocol-level cryptography.
- Bridges, oracles, guardians and cross-chain trust.
- Tokenised assets and long-term ownership records.
- Recovery, migration, customer communication and ecosystem coordination.

## Important considerations

Blockchain systems differ in their signature schemes, address formats, key derivation, consensus mechanisms, scripting or virtual machine models, governance and upgrade processes. A dependency should be assessed against the actual network, implementation and protocol version. Do not assume that conclusions for one blockchain apply to another.

HSM, MultiSig and MPC describe custody or authorisation architectures. They do not, by themselves, establish resistance to quantum attacks. Assess the algorithms and cryptographic constructions used by each component.

A post-quantum migration may require coordination with network developers, protocol governance, wallet providers, custodians, exchanges, validators, bridges and customers. An organisation may control its own application and custody stack but not the underlying public blockchain protocol.

This module is assessment and planning guidance. It does not prescribe a cryptographic construction, recommend a specific blockchain, or provide production implementation instructions.

## How to use the module

1. Identify the digital asset services and networks in scope.
2. Map the lifecycle of keys, wallets, transactions and custody operations.
3. Record algorithms, cryptographic functions, public key exposure and dependencies.
4. Assess confidentiality, ownership, authenticity and transaction integrity risks.
5. Assess protocol, wallet, supplier, hardware and ecosystem migration constraints.
6. Identify which changes are under organisational control and which require external coordination.
7. Develop staged migration plans with testing, recovery and customer-protection measures.

**Author:** Santosh Pillai  
**Website:** https://santoshpillai.com  
**LinkedIn:** https://www.linkedin.com/in/santhoshk1/
