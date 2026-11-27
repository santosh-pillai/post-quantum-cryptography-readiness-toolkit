# Enterprise PQC Readiness Assessment

## Purpose

This questionnaire helps an organisation understand how well it is preparing for the transition to post-quantum cryptography (PQC). It covers governance, cryptographic discovery, risk, suppliers, architecture, migration and ongoing oversight.

The assessment is intended to identify gaps and support decisions. It is not a certification, a compliance assessment or proof that an organisation is quantum-safe.

## How to complete the assessment

For each question, select the response that best reflects the current position. Record the evidence, accountable owner and any follow-up action.

Use these responses:

| Response | Meaning |
|---|---|
| 0 | Not in place |
| 1 | Informal or limited |
| 2 | Documented, but only partly implemented |
| 3 | Implemented and supported by evidence |
| N/A | Not applicable, with an explanation |

Use Unknown where the organisation cannot confirm the position. Unknown should be treated as an information gap, not as a positive response.

## 1. Governance and accountability

**1.1 Executive ownership**  
Has an executive sponsor or governance body been assigned responsibility for PQC readiness?

Evidence: Sponsor appointment, committee terms of reference or approved programme charter.

**1.2 Programme ownership**  
Is there an accountable programme owner who coordinates security, architecture, infrastructure, applications, procurement and business stakeholders?

Evidence: Named owner, responsibilities and governance arrangements.

**1.3 Strategy and policy**  
Has the organisation documented how it will identify and manage cryptographic risks associated with future quantum capabilities?

Evidence: Security strategy, risk policy, technology roadmap or approved programme plan.

**1.4 Skills and resources**  
Have the skills, budget and technical resources required for discovery, assessment and migration planning been considered?

Evidence: Resource plan, budget proposal or training plan.

## 2. Business information and service context

**2.1 Critical services**  
Have critical business services and their supporting systems been identified for the assessment?

Evidence: Business impact analysis, service catalogue or architecture inventory.

**2.2 Confidentiality lifetime**  
Have data owners identified information that must remain confidential for many years?

Evidence: Data classification, retention schedules and data owner statements.

**2.3 Long-lived records**  
Have archives, backups, replicated data and long-lived signed records been considered?

Evidence: Data lifecycle documentation and storage architecture.

**2.4 Business impact**  
Have the consequences of confidentiality loss, signature forgery or failure of cryptographic trust been considered for critical services?

Evidence: Risk assessment and business impact analysis.

## 3. Cryptographic discovery

**3.1 Inventory**  
Does the organisation maintain an inventory of cryptographic assets, algorithms, protocols, certificates and relevant dependencies?

Evidence: Cryptographic inventory with defined scope and owners.

**3.2 Discovery process**  
Is there a repeatable process for identifying cryptographic use through architecture reviews, configuration checks, source review and supplier engagement?

Evidence: Discovery procedure and assessment records.

**3.3 Purpose and context**  
Does the inventory distinguish key establishment, encryption, digital signatures, authentication and other cryptographic uses?

Evidence: Inventory fields and validated examples.

**3.4 Internal and external coverage**  
Does discovery cover internal systems, external services, cloud, SaaS, endpoints, applications and relevant third parties?

Evidence: Scope statement and coverage record.

**3.5 Evidence validation**  
Are material inventory entries checked with system owners or supporting configuration and product evidence?

Evidence: Owner confirmations and evidence references.

**3.6 Unknown dependencies**  
Are missing or uncertain details recorded as gaps with accountable owners and follow-up dates?

Evidence: Findings or action register.

**3.7 Component-level inventory**  
Where a more detailed view is needed, does the organisation record cryptographic libraries, modules, firmware, services and software dependencies in a structured component-level inventory or CBOM?

Evidence: CBOM or equivalent component register, dependency records and documented scope. A specific exchange format is not required by this question.

## 4. Risk assessment and prioritisation

**4.1 Risk criteria**  
Has the organisation defined how it will assess sensitivity, confidentiality lifetime, business criticality and cryptographic exposure?

Evidence: Risk assessment method.

**4.2 Harvest now, decrypt later**  
Has the organisation considered whether encrypted information could remain valuable beyond the period in which quantum attacks may become practical?

Evidence: Data owner analysis and risk scenarios.

**4.3 Signature and trust exposure**  
Has the organisation assessed the role of public-key signatures in identity, code signing, software updates, documents and trust services?

Evidence: Architecture and application assessment.

**4.4 Migration complexity**  
Is migration complexity assessed separately from cryptographic risk?

Evidence: Risk register and migration dependency assessment.

**4.5 Risk ownership**  
Are material findings assigned to risk owners with agreed treatment decisions?

Evidence: Risk register and approved actions.

## 5. Supplier and technology readiness

**5.1 Critical suppliers**  
Have critical cloud, SaaS, software, infrastructure and managed service providers been identified for PQC assessment?

Evidence: Supplier inventory and criticality classification.

**5.2 Product-specific evidence**  
Does the organisation request evidence that identifies the product, version, region, configuration and availability status of claimed PQC capabilities?

Evidence: Supplier responses, release notes and support matrices.

**5.3 Hardware and key management**  
Have HSM, KMS, TPM, smart card and other hardware dependencies been considered?

Evidence: Architecture records and supplier documentation.

**5.4 Procurement**  
Are PQC support, cryptographic agility and migration assistance being considered in relevant procurement and renewal decisions?

Evidence: Procurement standards and contract review records.

## 6. Architecture and cryptographic agility

**6.1 Architecture standards**  
Are cryptographic requirements included in architecture and solution design reviews?

Evidence: Architecture principles and review checklists.

**6.2 Cryptographic agility**  
Can relevant applications and services change cryptographic algorithms or profiles through a controlled process?

Evidence: Design documentation and implementation examples.

**6.3 PKI and certificates**  
Have certificate authorities, trust stores, certificate lifecycles and relying parties been considered?

Evidence: PKI inventory and transition assessment.

**6.4 Interoperability**  
Are dependencies between clients, servers, partners and suppliers understood before migration?

Evidence: Interface inventory and test plans.

## 7. Migration planning and assurance

**7.1 Target-state planning**  
Has the organisation identified applicable standards and protocol profiles for priority use cases?

Evidence: Architecture decisions and standards mapping.

**7.2 Testing**  
Are interoperability, performance, capacity and operational tests planned before production migration?

Evidence: Test strategy and acceptance criteria.

**7.3 Change and rollback**  
Are change approval, staged deployment, fallback and rollback procedures documented?

Evidence: Change procedures and migration runbooks.

**7.4 Delivery ownership**  
Are migration actions assigned to accountable business and technical owners?

Evidence: Action plan with dates and dependencies.

**7.5 Residual risk**  
Are exceptions and residual risks approved through the organisation's normal risk governance?

Evidence: Risk acceptance records.

## 8. Ongoing governance

**8.1 Reporting**  
Does management receive evidence-based reporting on scope, findings, supplier gaps and migration progress?

Evidence: Management reports and meeting records.

**8.2 Standards review**  
Is there an owner and review process for relevant standards, errata and implementation guidance?

Evidence: Standards register and review record.

**8.3 Supplier review**  
Are supplier claims and product support revisited when services, versions or roadmaps change?

Evidence: Supplier review schedule.

**8.4 Inventory maintenance**  
Is the inventory updated when systems, suppliers, applications or cryptographic configurations change?

Evidence: Change management and inventory update records.

## Recording results

For each question, record:
- Response.
- Evidence reference.
- Evidence date.
- Evidence confidence.
- Accountable owner.
- Identified gap.
- Follow-up action and target date.

Use the [scoring and interpretation guide](scoring-and-interpretation.md) to summarise results. Use the [risk prioritisation method](risk-prioritisation.md) to evaluate material exposures.

## Important limitations

The questionnaire is a structured prompt for discussion. It does not prove that all cryptographic dependencies have been found. A high score should not conceal a serious weakness in a critical service. A low score may reflect missing evidence rather than a confirmed vulnerability.

**Author:** Santosh Pillai  
**Website:** https://santoshpillai.com  
**LinkedIn:** https://www.linkedin.com/in/santhoshk1/
