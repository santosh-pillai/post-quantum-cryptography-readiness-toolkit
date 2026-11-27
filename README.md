# PQC-Compass: Post-Quantum Readiness Toolkit

PQC-Compass is an independent, practical resource for organisations preparing for the transition to post-quantum cryptography. It brings together assessment guidance, working templates, migration planning material and architecture references for security and technology teams.

The project is deliberately documentation-based. It does not require organisations to install software, run agents, deploy a service or maintain external software dependencies.

## Who this is for

The toolkit is intended for CISOs, security leaders, enterprise and solution architects, cryptography and PKI teams, application and infrastructure owners, technology risk professionals, procurement teams and internal audit.

## Start with the area you need

| Need | Resource |
|---|---|
| Understand the threat | [PQC fundamentals](docs/pqc-fundamentals.md) |
| Review current standards | [Standards reference](docs/standards-reference.md) |
| Assess organisational readiness | [Readiness questionnaire](assessment/pqc-readiness-questionnaire.md) |
| Understand the scoring approach | [Assessment scoring guide](tools/pqc-assessment-scoring-guide.md) |
| Build a cryptographic inventory | [Inventory guide](docs/cryptographic-inventory-guide.md) and [inventory CSV](templates/cryptographic-inventory.csv) |
| Prioritise exposure | [Risk prioritisation matrix](assessment/pqc-risk-prioritization-matrix.md) |
| Assess a supplier | [Vendor questionnaire](assessment/vendor-questionnaire.md) and [evidence checklist](assessment/vendor-evidence-checklist.md) |
| Plan migration | [Migration roadmap](roadmap/pqc-migration-roadmap.md) and [migration playbook](roadmap/migration-playbook.md) |
| Review architecture | [Enterprise reference architecture](architecture/enterprise-reference-architecture.md) |
| Brief senior management | [CISO handbook](ciso/ciso-handbook.md) and [board briefing template](ciso/board-briefing-template.md) |

## What the repository contains

### Assessment and discovery
- Cryptographic inventory guidance and template.
- Organisational readiness questionnaire and scoring guide.
- Risk prioritisation methodology.
- Architecture discovery checklist.
- Vendor readiness questionnaire and evidence checklist.

### Migration and architecture
- Phased enterprise migration roadmap.
- Migration planning playbook.
- Enterprise reference architecture.
- Guidance for cloud and hybrid environments.
- PKI and certificate transition considerations.
- Cryptographic agility guidance.

### Governance and executive resources
- CISO handbook.
- Board briefing template.
- Executive assessment report template.
- Vendor assessment, data asset, action plan and decision log templates.

## A suggested way to use the toolkit

1. Agree the scope, sponsor and accountable owners.
2. Identify critical services and information with long confidentiality requirements.
3. Build an inventory of cryptographic use across applications, infrastructure, cloud services and suppliers.
4. Validate inventory records with system owners and evidence.
5. Assess exposure and migration complexity as separate considerations.
6. Agree priorities, target-state options, suppliers and testing needs.
7. Manage migration through approved change, operational acceptance and ongoing governance.

## Standards and reference material

The toolkit references authoritative NIST publications, including:

- FIPS 203, Module-Lattice-Based Key-Encapsulation Mechanism Standard (ML-KEM).
- FIPS 204, Module-Lattice-Based Digital Signature Standard (ML-DSA).
- FIPS 205, Stateless Hash-Based Digital Signature Standard (SLH-DSA).
- SP 800-227, Recommendations for Key-Encapsulation Mechanisms.
- IR 8547, Transition to Post-Quantum Cryptography Standards. NIST published the final report on 27 October 2026.
- CSWP 39upd1, Considerations for Achieving Crypto Agility: Strategies and Practices. NIST published the final update on 29 June 2026.

See the [standards reference](docs/standards-reference.md) and [primary references](REFERENCES.md) for links and review notes. Always check the issuing body for current status, errata and revisions before relying on a publication.

## Scope and limitations

PQC-Compass is a planning and assessment resource. It is not a cryptographic implementation, automated scanner, certification scheme, compliance attestation or guarantee of security. It does not establish that an organisation or product is quantum-safe.

Assessment results depend on the scope, evidence and expertise applied. A partial inventory, external TLS check or general vendor statement cannot establish complete cryptographic exposure or readiness. Organisations should adapt the material to their own technology, risk appetite, legal obligations and sector requirements.

Do not place private keys, credentials, secrets, personal data or confidential organisational information in public issues or contributions. Keep completed internal assessments in approved organisational repositories.

## Maintenance approach

The repository contains documents and templates only. It has no software packages, runtime components, agents, API integrations or backend services. Maintenance focuses on reviewing standards references, source links, methodology and template quality. See [MAINTENANCE.md](MAINTENANCE.md).

## Contributing

Suggestions and peer review are welcome. Please read [CONTRIBUTING.md](CONTRIBUTING.md) before opening an issue or submitting a change.

## Author

**Santosh Pillai**

Website: https://santoshpillai.com  
LinkedIn: https://www.linkedin.com/in/santhoshk1/

## Licence

Unless otherwise stated, the documentation and templates are available under the Creative Commons Attribution 4.0 International licence. See [LICENSE.md](LICENSE.md). Third-party standards and publications remain subject to their own terms.

**Last reviewed:** 27 November 2026
