# Post-Quantum Cryptography Readiness Toolkit
## Enterprise Post-Quantum Cryptography Readiness and Migration

Post-Quantum Cryptography Readiness Toolkit is a practical reference for organisations preparing for the transition to post-quantum cryptography. It brings assessment guidance, cryptographic inventory resources, supplier questions, architecture considerations and migration planning into one place.

The material is written for security and technology teams that need to understand where cryptography is used, what needs attention and how to plan a controlled transition.

The repository contains documents and templates only. There is no software to install, no agent to deploy, no service to operate and no package dependency to maintain.

## Who may find this useful

CISOs, security leaders, enterprise architects, solution architects, PKI and cryptography specialists, application and infrastructure teams, technology risk professionals, procurement teams and internal auditors.

## Start here

| You need to | Start with |
|---|---|
| Understand the quantum threat and PQC | [PQC overview](fundamentals/pqc-overview.md) |
| Find the relevant standards and guidance | [Standards and guidance](fundamentals/standards-and-guidance.md) |
| Find the primary source library | [Primary references](REFERENCES.md) |
| Assess organisational readiness | [Enterprise readiness assessment](assessment/enterprise-readiness-assessment.md) |
| Interpret the results | [Scoring and interpretation](assessment/scoring-and-interpretation.md) |
| Prioritise exposure | [Risk prioritisation](assessment/risk-prioritisation.md) |
| Build a cryptographic inventory | [Inventory guide](inventory/cryptographic-inventory-guide.md) and [inventory template](inventory/cryptographic-inventory.csv) |
| Record cryptographic components and dependencies | [CBOM guidance](inventory/cryptographic-inventory-guide.md#6-cryptographic-bill-of-materials-cbom) and [CBOM template](inventory/cryptographic-bom-template.csv) |
| Assess a supplier | [Vendor questionnaire](vendors/vendor-assessment-questionnaire.md) and [evidence checklist](vendors/vendor-evidence-checklist.md) |
| Review architecture | [Enterprise architecture](architecture/enterprise-pqc-architecture.md) |
| Understand cryptographic agility | [Cryptographic agility](architecture/cryptographic-agility.md) |
| Plan the transition | [Migration roadmap](migration/enterprise-migration-roadmap.md) |
| Prepare an executive update | [CISO guidance](governance/ciso-guidance.md) and [board briefing](governance/board-briefing-template.md) |
| Understand UAE policy and guidance | [UAE PQC policy and guidance](jurisdictional-guidance/uae-pqc-policy-and-guidance.md) |
| Assess blockchain and digital asset environments | [Digital assets module](industry-modules/digital-assets/README.md) |

## Downloadable Templates

The toolkit includes editable Excel and Word templates for enterprise readiness assessment, asset discovery, supplier due diligence, reporting and executive communication. The recommended workflow is to assess readiness, document assets and migration actions, evaluate suppliers, report findings and brief leadership.

| Workflow order | Resource | Format | Download |
|---:|---|---|---|
| 1 | Enterprise Readiness Workbook | Excel | [Download XLSX](https://raw.githubusercontent.com/santosh-pillai/post-quantum-cryptography-readiness-toolkit/main/templates/PQC_Readiness_Toolkit_Enterprise_Readiness_Workbook.xlsx?download=1) |
| 2 | Digital Asset Assessment and Migration Checklist | Word | [Download DOCX](https://raw.githubusercontent.com/santosh-pillai/post-quantum-cryptography-readiness-toolkit/main/templates/PQC_Readiness_Toolkit_Digital_Asset_Assessment_and_Migration_Checklist.docx?download=1) |
| 3 | Vendor Assessment Questionnaire | Word | [Download DOCX](https://raw.githubusercontent.com/santosh-pillai/post-quantum-cryptography-readiness-toolkit/main/templates/PQC_Readiness_Toolkit_Vendor_Assessment_Questionnaire.docx?download=1) |
| 4 | Readiness Assessment Report Template | Word | [Download DOCX](https://raw.githubusercontent.com/santosh-pillai/post-quantum-cryptography-readiness-toolkit/main/templates/PQC_Readiness_Toolkit_Assessment_Report_Template.docx?download=1) |
| 5 | Board Briefing Template | Word | [Download DOCX](https://raw.githubusercontent.com/santosh-pillai/post-quantum-cryptography-readiness-toolkit/main/templates/PQC_Readiness_Toolkit_Board_Briefing_Template.docx?download=1) |

[Download all five templates as a ZIP package](https://raw.githubusercontent.com/santosh-pillai/post-quantum-cryptography-readiness-toolkit/main/templates/PQC_Readiness_Toolkit_Downloadable_Templates_Pack.zip?download=1).

The workbook contains assessment, inventory, supplier, migration, governance and digital asset worksheets. The Word documents are editable starting points. Adapt all templates to the organisation's scope, evidence, risk methodology and applicable obligations before operational use.

See the [templates directory](templates/README.md) for the complete file list and usage sequence.

## Repository contents

### Fundamentals
A clear explanation of post-quantum cryptography, the main quantum-related risks and the standards that organisations should understand.

### Assessment
A structured questionnaire, scoring approach and risk prioritisation method. The assessment is intended to support decisions, not produce a certification.

### Inventory
Practical guidance and templates for recording cryptographic use, business context, ownership, evidence, long-lived sensitive information and component dependencies. The CBOM material extends the main inventory with structured records of cryptographic components and their relationships.

### Supplier assessment
Questions and evidence requirements for assessing the PQC readiness of cloud providers, SaaS suppliers, software vendors and other critical third parties.

### Architecture
Reference material for enterprise environments, cryptographic agility, PKI, certificates, cloud and hybrid infrastructure.

### Migration
A phased approach from governance and discovery through risk assessment, design, testing, migration and ongoing oversight.

### Governance
Guidance for CISOs, executive reporting and management decisions.

### Jurisdictional guidance
A reference to UAE national and Dubai-level PQC developments. It is a starting point for applicability analysis, not a legal interpretation or a statement that every requirement applies to every organisation.

### Industry modules
The digital assets module extends the enterprise method to wallets, custody, transaction signing, blockchain protocols, smart contracts and related dependencies.

## Recommended way to use the material

1. Agree the scope, sponsor and accountable owners.
2. Identify critical services and information that must remain confidential for a long period.
3. Record where cryptography is used across applications, infrastructure, cloud services and suppliers.
4. Validate the inventory with system owners and supporting evidence.
5. Record component-level dependencies where a more detailed CBOM view is useful.
6. Assess confidentiality exposure, signature and trust exposure, and migration complexity separately.
7. Agree priorities, target-state options and supplier actions.
8. Test proposed changes before production migration.
9. Track decisions, exceptions, residual risk and progress through normal governance.

## Scope and limitations

Post-Quantum Cryptography Readiness Toolkit is an independent assessment and planning resource. It is not a cryptographic implementation, automated scanner, certification scheme, compliance attestation or guarantee of security. It does not establish that an organisation, service or product is quantum-safe.

The quality of an assessment depends on its scope, evidence and the experience of the people conducting it. A perimeter TLS check, partial inventory or general supplier statement cannot establish complete cryptographic exposure or readiness.

The CBOM template is a lightweight documentation aid. It is not a CycloneDX BOM or a claim of conformance with ECMA-424. Organisations requiring machine-readable exchange should consult the relevant specification.

Jurisdictional material is provided for awareness and initial scoping. Organisations should confirm applicability with their legal, compliance and regulatory teams and consult the current source publications.

Organisations should adapt the material to their technology, risk appetite, legal obligations, sector requirements and supplier arrangements. Always validate technical decisions against current standards and product documentation.

Do not place private keys, credentials, secrets, personal data or confidential organisational information in public issues or contributions. Completed internal assessments should be stored in approved organisational repositories.

## Maintenance

This repository deliberately avoids software dependencies and runtime components. Maintenance is focused on reviewing standards references, technical guidance and templates. See [MAINTENANCE.md](MAINTENANCE.md). Automated repository checks and release validation are documented in [QUALITY_ASSURANCE.md](QUALITY_ASSURANCE.md).

## Author

**Santosh Pillai**

Website: https://santoshpillai.com  
LinkedIn: https://www.linkedin.com/in/santhoshk1/

## Licence

Unless a file states otherwise, the material is available under the Creative Commons Attribution 4.0 International licence. See [LICENSE.md](LICENSE.md).

**Content review date:** 2026-11-30
