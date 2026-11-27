# Wallet and Custody PQC Assessment

## Purpose

This guide provides a focused review structure for wallet, private key and digital asset custody environments. Use it with the [Digital Asset PQC Readiness Assessment](digital-asset-pqc-readiness.md) and the [Blockchain Cryptographic Inventory](blockchain-cryptographic-inventory.csv).

The objective is to identify cryptographic dependencies and operational constraints. This document does not specify how to build a wallet, design a signing protocol or replace an existing custody architecture.

## 1. Establish the wallet and custody model

For each service, record:
- Network and protocol.
- Asset and token types supported.
- Wallet category and address model.
- Custody model and accountable service owner.
- Signing service, key-management platform and hardware dependencies.
- Transaction initiation, approval, signing, broadcast and settlement flow.
- Customer, partner and third-party dependencies.

Distinguish customer-controlled wallets from keys controlled by the organisation or its service providers.

## 2. Review cryptographic key and signing dependencies

For each network and wallet implementation, identify:
- Signature algorithm and curve or parameter set.
- Key generation and derivation method.
- Public key representation and when it becomes observable.
- Address derivation and script or account model.
- Transaction signing and verification method.
- Key rotation, revocation and recovery constraints.
- Software libraries, firmware, APIs and protocol versions involved.

Do not assume that an address alone reveals the complete cryptographic state. Confirm the public key exposure and signing model for the specific network and transaction type.

## 3. Review custody controls

| Area | Assessment questions |
|---|---|
| HSM | Which algorithms and key types are supported by the deployed model and firmware? What is the supplier's migration position? |
| MultiSig | Which signature scheme and on-chain verification mechanism are used? How are signers and recovery paths managed? |
| MPC | Which underlying cryptographic protocol, assumptions and signature scheme are used? What changes would a migration require? |
| Key ceremonies | Are generation, backup, restoration, rotation and destruction processes documented and evidenced? |
| Access control | Are initiation, approval and signing duties separated? Are policy decisions logged and independently reviewable? |
| Recovery | Can assets be recovered if a key, participant, device, service or algorithm becomes unsupported? |
| Vendor dependencies | Are product version, firmware, service region, support status and migration roadmap verified? |

HSM, MultiSig and MPC are not PQC algorithms. Their presence does not automatically make the custody service resistant to quantum attacks. The underlying cryptographic algorithms and protocol constructions must be assessed.

## 4. Review transaction authorisation

Map the full transaction lifecycle:
1. Transaction request and destination validation.
2. Policy checks and risk controls.
3. Approval and quorum requirements.
4. Cryptographic signing.
5. Transaction broadcast.
6. Blockchain confirmation and reconciliation.
7. Audit evidence and customer notification.

Identify which steps depend on public-key signatures and which depend on separate access-control or business policy mechanisms. Consider whether a future change in signature format or size would affect APIs, transaction encoding, approval workflows, hardware limits or external counterparties.

## 5. Review customer and legacy wallet migration

Consider:
- Whether customers can migrate to a supported wallet or address model.
- How customers will be authenticated during migration.
- How ownership continuity will be established.
- Whether old and new signing methods may need a controlled transition period.
- How lost, inactive or inaccessible wallets will be handled.
- Whether a network protocol upgrade is required.
- How customer support, dispute handling and fraud controls will operate.
- How long migration support must remain available.

Do not assume that assets can be moved after a signature mechanism is no longer trusted. Migration plans should be developed before a dependency becomes unusable or unacceptable.

## 6. Evidence checklist

Request and review, where relevant:
- Wallet and custody architecture diagrams.
- Supported network and protocol version list.
- Cryptographic algorithm and key-type inventory.
- Key ceremony and lifecycle procedures.
- HSM and signing platform product support statements.
- MultiSig or MPC protocol documentation and supplier evidence.
- Transaction approval and signing workflow records.
- Recovery and disaster recovery test evidence.
- Customer migration and communication plans.
- Network upgrade and ecosystem dependency analysis.
- Interoperability, performance and operational test plans.

Evidence should identify the product, version, configuration, deployment model and date. A general supplier statement is not sufficient for a critical custody dependency.

## 7. Assessment record

| Field | Record |
|---|---|
| Service and wallet type | [Details] |
| Network and protocol version | [Details] |
| Custody model | [Details] |
| Signing algorithm and key type | [Details] |
| Public key exposure context | [Details] |
| HSM or signing platform | [Product, version and firmware] |
| MultiSig or MPC dependency | [Construction and supplier] |
| Transaction workflow | [Reference] |
| Migration constraint | [Details] |
| Evidence confidence | [Verified / Corroborated / Declared / Unknown] |
| Risk owner and action date | [Details] |

Never place private keys, seed phrases, recovery shares, access tokens or confidential signing configurations in assessment records or public repository contributions.

**Author:** Santosh Pillai  
**Website:** https://santoshpillai.com  
**LinkedIn:** https://www.linkedin.com/in/santhoshk1/
