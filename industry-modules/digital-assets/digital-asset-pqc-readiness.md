# Digital Asset PQC Readiness Assessment

## Purpose

This assessment helps digital asset businesses identify cryptographic dependencies that may need attention as they prepare for post-quantum cryptography (PQC). It is intended for exchanges, custodians, wallet providers, tokenisation platforms, blockchain infrastructure operators and organisations that support digital asset services.

It extends the main Post-Quantum Cryptography Readiness Toolkit assessment. It is not a certification, blockchain security audit, smart contract audit or assurance that a network, wallet or asset is quantum-safe.

## Assessment scope

Record the networks, products, custody models, wallet types, smart contracts, infrastructure providers and business services included in the review. Identify exclusions and explain them.

For each response, record the evidence source, evidence date, accountable owner and any follow-up action. Use the main toolkit's response approach: 0 for not in place, 1 for informal or limited, 2 for documented but partly implemented, 3 for implemented and evidenced, N/A with rationale, and Unknown where the position cannot be confirmed.

Unknown should be treated as an information gap rather than a positive result.

## 1. Governance and network scope

**1.1 Ownership**  
Is there an executive sponsor and accountable owner for PQC readiness across digital asset services?

**1.2 Network and asset scope**  
Are supported blockchains, tokens, tokenised assets, wallet types, custody services and transaction flows documented?

**1.3 Responsibility boundaries**  
Has the organisation identified which cryptographic components it controls and which depend on public blockchain protocols, third parties or ecosystem governance?

**1.4 Risk governance**  
Are digital asset cryptographic risks recorded in enterprise technology and operational risk processes?

Evidence may include programme ownership, service catalogues, architecture records, network support lists, risk registers and governance decisions.

## 2. Wallets, keys and public key exposure

**2.1 Wallet inventory**  
Are hot, warm, cold, custodial, non-custodial, institutional and customer wallet types identified?

**2.2 Signature algorithms**  
Are the signature algorithms, key types, derivation methods and relevant protocol versions recorded for each supported network and wallet implementation?

**2.3 Public key exposure**  
Has the organisation assessed when public keys become visible on-chain or through transaction and account activity for each network and address model?

**2.4 Key lifecycle**  
Are key generation, distribution, storage, use, backup, recovery, rotation, revocation and destruction processes documented?

**2.5 Customer and legacy wallets**  
Can the organisation identify customer or legacy wallet arrangements that may not support future cryptographic migration?

Evidence may include wallet architecture, protocol documentation, configuration, key ceremony records, vendor evidence and controlled transaction tests. Never place private key material or seed phrases in the assessment.

## 3. Custody and transaction authorisation

**3.1 Custody architecture**  
Are HSMs, MultiSig arrangements, MPC services, signing services and key-management platforms inventoried with their algorithms and dependencies?

**3.2 Policy enforcement**  
Are transaction approval policies independent of, and traceable to, the cryptographic signing operations that enforce them?

**3.3 Signing dependencies**  
Are quorum, threshold, participant, coordinator and recovery dependencies documented where applicable?

**3.4 Hardware and product support**  
Have suppliers confirmed support, lifecycle constraints and migration options for relevant key types and algorithms in the actual product and deployed version?

**3.5 Recovery and continuity**  
Have recovery, disaster recovery, key loss and emergency access arrangements been assessed for a future migration?

An HSM, MultiSig or MPC label should not be treated as proof of post-quantum resistance. Assess the actual cryptographic constructions and supported algorithms.

## 4. Blockchain protocol and consensus

**4.1 Consensus dependencies**  
Are validator, node, staking, consensus and network authentication keys identified?

**4.2 Protocol migration**  
Is there a documented process for tracking protocol upgrades, community proposals, network governance decisions and migration support?

**4.3 Signature verification**  
Have on-chain signature verification mechanisms, precompiles, native cryptographic operations or script capabilities been identified where relevant?

**4.4 Network lifecycle**  
Can the organisation identify networks where a cryptographic transition may require a coordinated protocol upgrade, hard fork, address migration or validator transition?

**4.5 Operational coordination**  
Are network developers, validators, node operators, wallet providers and service providers included in relevant planning?

Evidence may include protocol specifications, network release notes, governance proposals, validator documentation and supplier transition statements.

## 5. Smart contracts, bridges and external trust

**5.1 Smart contract dependencies**  
Have signature verification, cryptographic libraries, access-control mechanisms and upgrade authorities been identified in relevant contracts?

**5.2 Upgradeability**  
Are contract upgrade controls, administrative keys, proxy patterns and migration constraints documented?

**5.3 Bridges and cross-chain services**  
Are bridge validators, guardians, relayers, threshold signatures, multisignature arrangements and message verification mechanisms recorded?

**5.4 Oracles and external services**  
Are oracle signing keys, message authentication and other external trust dependencies included?

**5.5 Evidence and review**  
Have critical contracts and integrations been reviewed against the deployed source, bytecode, configuration and current protocol version?

This assessment does not replace an independent smart contract or bridge security review.

## 6. Tokenised assets and long-term ownership

**6.1 Ownership duration**  
Have tokenised assets and records with long-term ownership or legal significance been identified?

**6.2 Transfer and recovery**  
Are future key rotation, ownership transfer, recovery and customer notification processes understood?

**6.3 Legal and business constraints**  
Have legal, contractual, registry and business requirements for maintaining ownership and transaction records been considered?

**6.4 Historical records**  
Are signed transaction records and off-chain evidence that may need long-term authenticity included in the review?

## 7. Suppliers and ecosystem dependencies

**7.1 Critical suppliers**  
Have custody providers, HSM vendors, wallet software suppliers, cloud providers, node infrastructure and blockchain analytics or transaction services been identified?

**7.2 Product-specific evidence**  
Do suppliers provide evidence for the actual product, version, configuration, region and use case?

**7.3 Roadmap and constraints**  
Are standards support, migration dependencies, product lifecycle, end-of-support dates and customer actions documented?

**7.4 Ecosystem readiness**  
Are dependencies on network foundations, protocol developers, validators, exchanges, wallet providers and counterparties understood?

## 8. Migration planning and assurance

**8.1 Target-state decisions**  
Are target standards and protocol profiles selected through a documented design process rather than custom cryptographic constructions?

**8.2 Interoperability**  
Are wallet, custody, transaction, node, bridge and counterparty compatibility tests planned?

**8.3 Performance and fees**  
Have signature, key and transaction size changes been assessed for storage, throughput, block or gas limits, latency and transaction cost where applicable?

**8.4 Customer protection**  
Are customer communication, migration support, recovery, exception and dispute handling considered?

**8.5 Rollback and incident response**  
Are failure handling, staged rollout, monitoring and recovery procedures documented?

**8.6 Residual risk**  
Are risks that depend on public network governance or third-party adoption explicitly recorded and accepted by accountable owners?

## Recording and interpreting results

Use the main [Assessment Scoring and Interpretation](../../assessment/scoring-and-interpretation.md) approach if a score is needed. Report domain results separately and show Unknown responses, evidence confidence, scope limitations and open actions.

Do not compare different networks or organisations using scores unless their scope, evidence and scoring method are demonstrably comparable.

## Suggested outputs

- Digital asset cryptographic inventory.
- Wallet and custody dependency map.
- List of networks and protocols with migration dependencies.
- Risk register covering confidentiality, signature, ownership and transaction integrity exposure.
- Supplier evidence and ecosystem dependency register.
- Prioritised migration action plan.
- Executive summary of decisions, external dependencies and residual risk.

**Author:** Santosh Pillai  
**Website:** https://santoshpillai.com  
**LinkedIn:** https://www.linkedin.com/in/santhoshk1/
