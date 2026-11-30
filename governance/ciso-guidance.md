# CISO Guidance for the Post-Quantum Transition

## Executive perspective

Post-quantum cryptography readiness is a technology risk and resilience programme. It is not simply a cryptography upgrade or an infrastructure project.

The CISO's role is to establish accountability, connect technical discovery to business information and services, oversee supplier dependencies and give leadership a clear view of risk, investment and progress.

## What security leaders should understand

A sufficiently capable, fault-tolerant quantum computer could undermine some widely used public-key cryptography. The timing remains uncertain, but preparation requires time. Inventories, supplier engagement, architecture changes and PKI transitions may take years.

Information captured today may remain sensitive for many years. Confidentiality lifetime is therefore an important part of risk prioritisation.

PQC affects more than key establishment. Digital signatures, certificates, identity, software distribution, hardware, suppliers and long-lived records may also be affected.

NIST has published FIPS 203 for ML-KEM, FIPS 204 for ML-DSA and FIPS 205 for SLH-DSA. NIST IR 8547, published as final in October 2026, describes NIST's transition approach.

NIST continues to develop additional standards. FIPS 206, based on Falcon, remains in development; HQC has been selected for standardisation; and additional signature candidates remain under evaluation. NIST updated its notice on 2026-07-29 to record that the HAWK development team had withdrawn its candidate following a reported mathematical vulnerability. These activities should not be treated as final published standards or deployed product capabilities.

A perimeter scan, supplier announcement or single maturity score cannot establish complete enterprise readiness.

## CISO responsibilities

### Governance
- Appoint an executive sponsor and accountable programme owner.
- Define scope, risk appetite, reporting and escalation.
- Establish a working group across architecture, infrastructure, application, PKI, procurement, legal, privacy, data and business teams.
- Ensure material decisions and exceptions are recorded.

### Risk management
- Identify long-lived sensitive information.
- Establish an inventory of cryptographic use and dependencies.
- Prioritise according to data lifetime, business impact, cryptographic purpose and exposure.
- Assess migration complexity separately.
- Record unknowns, assumptions and residual risk.

### Architecture and technology
- Require target-state decisions to reference current standards and protocol profiles.
- Promote cryptographic agility and lifecycle management.
- Ensure that migration is tested for interoperability, performance and operational support.
- Avoid custom cryptographic algorithms and unsupported protocol constructions.

### Supplier risk
- Obtain product, version and region-specific evidence from critical suppliers.
- Distinguish deployed capability from preview, roadmap and research statements.
- Include migration support and change notification in procurement discussions.

### Reporting
- Report inventory coverage, evidence quality, material exposure, supplier gaps, target-state decisions, migration progress and decisions required.
- Avoid claims that the organisation is quantum-safe when assessment scope is incomplete.

## Questions for management

1. Which business services depend on public-key cryptography?
2. Which information must remain confidential for many years?
3. Do we know where RSA, finite-field Diffie-Hellman, ECDH and ECDSA are used and why?
4. Have internal services, cloud, SaaS, devices, PKI, backups and suppliers been considered?
5. Which inventory records are verified and which remain unknown?
6. Do critical suppliers have product-specific transition plans?
7. Which systems are difficult to upgrade or replace?
8. Can applications and services change cryptographic profiles safely?
9. Have identity, certificates, signatures, protocols and hardware been considered?
10. What funding, skills and decisions are needed?

## First 90 days: an illustrative plan

| Period | Focus | Example outputs |
|---|---|---|
| Days 1 to 30 | Mobilise and scope | Sponsor, charter, working group, critical service shortlist and supplier tiers |
| Days 31 to 60 | Discover and validate | Initial inventory, coverage statement, supplier requests and key unknowns |
| Days 61 to 90 | Assess and plan | Risk priorities, target-state decisions, migration work packages and executive briefing |

This is an illustrative structure. Large or complex organisations may need more time for discovery and validation.

## Board-level measures

Use indicators that are supported by evidence:
- Critical business services in scope.
- Inventory coverage and evidence confidence.
- Priority dependencies with accountable owners.
- Critical suppliers with product-specific evidence.
- Priority services with approved target-state decisions.
- Pilots completed against agreed acceptance criteria.
- Exceptions, residual risk and overdue actions.
- Funding and skills gaps.

Always state the scope, denominator and measurement date.

## Decisions the board may need to make

- Confirm executive sponsorship and risk ownership.
- Fund discovery and priority migration planning.
- Require critical suppliers to provide evidence and transition plans.
- Approve procurement and architecture policy changes.
- Accept or reject documented residual risk and time-bound exceptions.
- Resolve competing priorities across business and technology portfolios.

## Common mistakes

Avoid setting an enterprise-wide migration deadline before understanding the inventory. Do not treat every use of cryptography as equally urgent. Do not delegate the subject only to infrastructure teams. Do not assume a cloud or SaaS provider will resolve every dependency. Do not treat a roadmap as proof of current capability. Include code signing, firmware, identity and long-lived archives in the assessment.

## References

- [NIST IR 8547](https://csrc.nist.gov/pubs/ir/8547/final)
- [NIST PQC standards and publications](https://csrc.nist.gov/Projects/Post-Quantum-Cryptography/publications)
- [NIST PQC standardisation process](https://csrc.nist.gov/Projects/post-quantum-cryptography/post-quantum-cryptography-standardization)
- [NIST NCCoE migration FAQ](https://pages.nist.gov/nccoe-migration-post-quantum-cryptography/)
- [NIST CSWP 39upd1](https://csrc.nist.gov/pubs/cswp/39/upd1/considerations-for-achieving-crypto-agility/final)

**Author:** Santosh Pillai  
**Website:** https://santoshpillai.com  
**LinkedIn:** https://www.linkedin.com/in/santhoshk1/
