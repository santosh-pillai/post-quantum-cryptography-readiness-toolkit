# Changelog

This changelog distinguishes the toolkit's first official public release from the development milestones that preceded it. The 2.x entries below document pre-public development history; they are not earlier public releases.

## 1.0.0 - 2026-11-30

First official public release of the **Post-Quantum Cryptography Readiness Toolkit**.

### Included
- Enterprise PQC readiness assessment guidance and supporting assessment materials.
- Cryptographic inventory and Cryptographic Bill of Materials (CBOM) guidance.
- Supplier assessment, architecture, cryptographic agility and migration planning resources.
- Governance and executive reporting guidance.
- UAE-specific regulatory and jurisdictional material, with applicability caveats.
- Digital assets guidance covering wallet, custody, transaction, blockchain and smart contract dependencies.
- Five downloadable Office templates, including the Enterprise Readiness Workbook and supporting Word templates.
- Automated repository quality checks covering documentation links, CSV structure, Office files, downloadable package consistency, branding and external URLs.

### Scope
This is a documentation and planning toolkit. It does not itself discover or scan cryptographic assets, implement post-quantum algorithms, certify compliance, or guarantee quantum-safe security.

### Licence and attribution
- Documentation, text, diagrams and templates: **Creative Commons Attribution 4.0 International (CC BY 4.0)**, as described in the repository licence.
- Maintained by: Santosh Pillai
- Website: https://santoshpillai.com
- LinkedIn: https://www.linkedin.com/in/santhoshk1/

---

## Pre-public development history

The following entries preserve the development record leading up to the first official public release. These version numbers were used during repository development and should not be interpreted as previously published public releases.

### 2.3.0 - 2026-11-30

Aligned the project identity and downloadable template naming with the final project name, Post-Quantum Cryptography Readiness Toolkit.

#### Changes
- Updated the project title and references across the repository documentation.
- Standardised downloadable template filenames around the PQC Readiness Toolkit identity.
- Preserved the documentation-only scope, technical content and maintainer attribution.

### 2.2.1 - 2026-11-30

Updated technical and jurisdictional notes after a repository-wide content and reference review.

#### Changes
- Recorded the withdrawal of the HAWK candidate in the NIST additional digital signature evaluation.
- Added the NIST source for the updated candidate status.
- Clarified the Crypto Discovery Tool description and attributed its stated coverage to the Abu Dhabi Media Office announcement.
- Updated the content review dates in the affected guidance.

### 2.2.0 - 2026-11-30

Added downloadable Office templates for enterprise PQC readiness and migration.

#### Changes
- Added the 13-worksheet Enterprise Readiness Workbook in Excel format.
- Added Word templates for the readiness assessment report, board briefing, vendor questionnaire, and digital asset assessment and migration checklist.
- Added a ZIP package containing all five downloadable files.
- Added a templates directory index and linked the individual downloads from the repository README.
- Kept Office document properties restricted to the maintainer name, website and LinkedIn profile.

### 2.1.1 - 2026-11-27

Completed a quality review of the repository's technical references, assessment method, jurisdictional material and internal navigation.

#### Changes
- Fixed the README link to the numbered CBOM section.
- Added primary references for ECMA-424 and the CycloneDX Cryptography Registry, and clarified that the supplied CSV is not a conformant CycloneDX BOM.
- Updated NIST guidance to include the FIPS 204 errata planning note and current standardisation work for FIPS 206, HQC and additional signature candidates.
- Clarified how Unknown assessment responses affect scoring and added an assessment coverage measure.
- Added a CBOM-related question to the enterprise readiness assessment.
- Corrected the DESC PQC Guideline source URL and clarified the distinction between Critical Non-government Entities and other non-government entities under Dubai Law No. 15 of 2024.
- Replaced a redirected ETSI topic page with its current TC CYBER quantum-safe cryptography page and a direct migration framework report.
- Added or completed author attribution in supporting documents.
- Expanded the assessment report and board briefing templates to reflect the updated assessment approach.
- Reviewed every external HTTP/HTTPS URL found across the repository's tracked documents (28 unique URLs). Replaced the ETSI topic link that redirected away from PQC-specific content. Some destinations limited automated retrieval and could not be conclusively verified by the available checker.

### 2.1.0 - 2026-11-27

Expanded Post-Quantum Cryptography Readiness Toolkit with additional enterprise and industry-specific material.

#### Changes
- Added Cryptographic Bill of Materials guidance and a component-level template.
- Clarified separate risk considerations for long-term confidentiality and digital signatures or trust.
- Added UAE national and Dubai-level PQC policy and guidance references, with applicability caveats.
- Added a digital assets module covering wallet, custody, transaction, blockchain and smart contract dependencies.
- Added NIST IR 8547 transition milestones and clarified the distinction between NIST's general transition schedule and US federal system deadlines.
- Updated the README and maintenance guidance.
- Retained the documentation-only approach with no software dependencies or runtime services.

### 2.0.0 - 2026-11-27

The repository was restructured as an enterprise PQC readiness and migration resource.

#### Changes
- Replaced the previous document structure.
- Grouped the material into fundamentals, assessment, inventory, supplier assessment, architecture, migration and governance.
- Added a clear distinction between assessment guidance and technical implementation.
- Added supplier and evidence templates.
- Added architecture guidance for PKI, cloud and cryptographic agility.
- Added executive guidance and management reporting templates.
- Removed duplicate assessment and migration documents.
- Kept the repository documentation-only, with no software dependencies.

### Initial repository content

The initial repository baseline before the pre-public development milestones above.
