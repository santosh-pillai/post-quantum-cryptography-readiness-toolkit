# PQC Vendor Evidence Checklist

Use this checklist with the [Vendor Readiness Questionnaire](vendor-questionnaire.md). Request evidence that is proportionate to the supplier's criticality and the sensitivity of the information it processes.

| Evidence item | What to request | What to verify |
|---|---|---|
| Cryptographic inventory | Algorithms, protocols, purposes and product components | Is the scope product-specific? |
| Product support matrix | Standards, profiles, versions, regions and configurations | Is support available now or only planned? |
| Architecture documentation | Trust boundaries, protocol termination points, PKI and key management | Are managed components and subcontractors included? |
| Release notes | First supported release and known limitations | Is that release used by the organisation? |
| Protocol profile | Published specification or standards reference | Is it final, draft or experimental? |
| Interoperability testing | Test setup, peer implementations, versions and results | Does it cover the organisation's counterparties? |
| Performance testing | Latency, throughput, CPU, memory and network impact | Are workload assumptions stated? |
| Certificate lifecycle | Issuance, validation, renewal and revocation | Are all relying parties considered? |
| HSM and KMS | Supported firmware, APIs and key types | Does the evidence match the deployed model? |
| Security assurance | Relevant module validation or evaluation evidence | Does the scope match the product and version? |
| Migration plan | Dependencies, milestones, customer actions and rollback | Are owners and dates committed? |
| Update process | Handling of cryptographic defects, errata and changes | Are notification and remediation commitments clear? |
| Contractual commitments | Support scope and lifecycle obligations | Has legal and procurement reviewed the terms? |

## Evidence review record

For each item, record the evidence title, supplier, product and version, source location, date issued, date reviewed, evidence owner, scope, exclusions and reviewer conclusion.

## Warning signs

- A broad quantum-safe claim without a standard or use case.
- Roadmap dates presented as current product support.
- Evidence for a different product, version or region.
- No visibility of critical subcontractors.
- Hybrid support described without a protocol reference.
- No interoperability test evidence.
- No explanation of fallback or downgrade behaviour.
- No certificate, key or trust-store migration plan.
- Certification claims without a verifiable certificate and scope.

## Assessment outcome

- **Sufficient for planning:** evidence supports the stated capability within the defined scope.
- **Conditionally sufficient:** material gaps remain and have agreed actions.
- **Insufficient:** evidence does not support the supplier's claim or the intended use.
- **Not applicable:** the reason is documented and approved.

A satisfactory supplier response does not prove that the product is suitable for a particular workload. Customer-side architecture and interoperability validation are still required.

**Author:** Santosh Pillai  
**Website:** https://santoshpillai.com  
**LinkedIn:** https://www.linkedin.com/in/santhoshk1/
