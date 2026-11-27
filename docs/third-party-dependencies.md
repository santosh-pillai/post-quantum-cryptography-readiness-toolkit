# Third-Party and Supplier Dependency Guide

## Purpose

An organisation's cryptographic dependencies extend beyond systems it operates directly. Cloud providers, SaaS products, managed service providers, payment processors, software suppliers, identity services and device manufacturers may operate cryptographic functions on the organisation's behalf.

This guide helps security, procurement, architecture and third-party risk teams collect useful evidence about those dependencies.

## Build the supplier scope

Give priority to suppliers that:
- Store or process sensitive information with a long confidentiality lifetime.
- Provide identity, authentication, PKI, certificates, HSM or key-management services.
- Terminate TLS, VPN, API or other secure communication.
- Sign software, firmware, documents or transactions.
- Support a critical business service or regulated process.
- Operate products that the organisation cannot upgrade independently.

Record the product, service, version, region, deployment model, data type, business owner and supplier contact.

## Ask product-specific questions

1. Which algorithms and protocols are used by this service?
2. Where are public-key algorithms used for key establishment, signatures, authentication or trust?
3. Which final NIST PQC standards are supported today?
4. What exact product, version, SKU, region and configuration support those capabilities?
5. Is the capability generally available, in preview, planned or experimental?
6. Is it enabled by default or does it require customer configuration?
7. Which client versions, SDKs, hardware or partner systems are required?
8. What are the impacts on certificates, signatures, payload sizes, performance and interoperability?
9. How are fallback, downgrade prevention, monitoring and support handled?
10. What are the migration milestones, end-of-support dates and customer actions?

## Evidence hierarchy

Prefer product documentation that identifies the exact version and configuration. Also request release notes, support matrices, interoperability and performance test results, PKI and key-management documentation, applicable validation evidence and written migration commitments.

General marketing statements or roadmap announcements should not be treated as proof of current support.

A published algorithm standard does not establish that a product implements it correctly, has been validated or is suitable for the intended workload.

## Managing supplier gaps

Depending on the service and risk, options may include:
- Requesting a remediation plan with named owners and dates.
- Including support requirements in procurement or contract renewal.
- Changing configuration or service architecture.
- Using a technically valid compensating control.
- Planning an alternative supplier or service transition.
- Accepting residual risk temporarily through the organisation's risk process.

Record why the selected treatment is appropriate. A compensating control does not automatically remove the underlying cryptographic exposure.

## Procurement considerations

Subject to legal and commercial review, consider requirements for disclosure of cryptographic dependencies, product-specific PQC support, notice of material standards changes, migration assistance, support lifecycle, interoperability evidence and visibility of critical subcontractors.

Do not use generic clauses without adapting them to the service, supplier model and jurisdiction.

## Related resources

- [Vendor readiness questionnaire](../assessment/vendor-questionnaire.md)
- [Vendor evidence checklist](../assessment/vendor-evidence-checklist.md)
- [Vendor assessment register](../templates/vendor-assessment-register.csv)
- [NIST migration to PQC project](https://pages.nist.gov/nccoe-migration-post-quantum-cryptography/)

**Author:** Santosh Pillai  
**Website:** https://santoshpillai.com  
**LinkedIn:** https://www.linkedin.com/in/santhoshk1/
