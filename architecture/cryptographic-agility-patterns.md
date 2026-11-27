# Cryptographic Agility Architecture Patterns

## Purpose

This page describes design patterns that may help an organisation plan for cryptographic change. They are architecture review prompts, not production cryptographic specifications.

## Pattern 1: Cryptographic abstraction boundary

**Intent:** Keep business workflows separate from specific cryptographic implementation choices.

**Consider when:** Multiple applications use common cryptographic operations or the organisation expects to change libraries and algorithms over time.

**Design considerations:** Use established libraries and clear interfaces. Keep algorithm selection under approved policy. Log profile and implementation metadata without recording secrets.

**Risk:** A custom abstraction can hide unsafe defaults or make cryptographic changes difficult to review. Keep the interface limited and subject it to specialist review.

## Pattern 2: Governed cryptographic profiles

**Intent:** Define approved combinations of algorithms, parameters, protocols and use cases.

**Design considerations:** Version profiles and assign owners. Record rationale, effective dates, review dates, exceptions and retirement criteria.

**Risk:** A static allowlist can become stale. Establish a formal review process and test policy changes.

## Pattern 3: Versioned cryptographic artefacts

**Intent:** Enable signed or encrypted information to be identified and processed according to the relevant creation profile.

**Design considerations:** Follow established file formats and protocol specifications. Preserve required metadata and verification evidence for long-lived records.

**Risk:** An ad hoc metadata format can introduce downgrade or parsing problems. Do not invent a proprietary format without expert review.

## Pattern 4: Inventory-linked dependencies

**Intent:** Link cryptographic profile changes to affected services, products, suppliers and owners.

**Design considerations:** Use stable asset identifiers, record evidence dates, maintain dependency relationships and track follow-up actions.

**Risk:** An inventory without owners and review dates will become stale.

## Pattern 5: Controlled hybrid transition

**Intent:** Support a transition where an applicable protocol defines a combination of classical and post-quantum mechanisms.

**Design considerations:** Follow the exact published profile. Test both endpoints, negotiation, downgrade protection, telemetry and performance.

**Risk:** Do not invent a custom combiner or assume all hybrid modes have the same security properties.

## Pattern 6: Staged deployment and rollback

**Intent:** Introduce changes to representative workloads before wider rollout.

**Design considerations:** Define pilot cohorts, test cases, monitoring, change windows, rollback criteria and support ownership.

**Risk:** A rollback can reintroduce deprecated cryptography. Ensure it remains policy-compliant and approved through the organisation's risk process.

## Review questions

- Is a final standard and applicable profile identified?
- Do both ends of the relevant workflow support it?
- Is the capability available in the actual product version?
- Are key and certificate lifecycle requirements covered?
- Are failure and downgrade paths controlled?
- Can the change be monitored and supported?
- Are residual risks and assumptions recorded?

See [NIST CSWP 39upd1](https://csrc.nist.gov/pubs/cswp/39/upd1/final) for broader guidance on cryptographic agility.

**Author:** Santosh Pillai  
**Website:** https://santoshpillai.com  
**LinkedIn:** https://www.linkedin.com/in/santhoshk1/
