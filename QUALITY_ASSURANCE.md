# Repository Quality Assurance

This repository is a documentation and template toolkit. Quality checks focus on the integrity, consistency and usability of those materials rather than application builds or runtime tests.

## Automated checks

The GitHub Actions workflow at `.github/workflows/quality-checks.yml` runs on pushes to `main` and `quality/**` branches, pull requests targeting `main`, and manual dispatch.

It checks:

1. **Project identity:** flags legacy project-name references in text files.
2. **Markdown navigation:** checks relative file links and heading fragments.
3. **CSV structure:** checks UTF-8 readability, non-empty unique headers and consistent row widths.
4. **Office documents:** checks DOCX and XLSX ZIP-package integrity, required document parts, final project branding and the requested creator, website and LinkedIn metadata. The workbook check also verifies its 13 worksheets, 42 formulas and absence of cached formula-error cells.
5. **Download bundle:** checks ZIP integrity, verifies that the bundle contains the five named Office templates and confirms each packaged file is byte-for-byte identical to its repository counterpart.
6. **External references:** discovers HTTP and HTTPS URLs in Markdown, CSV and plain-text documentation and checks their HTTP responses.

Each run uploads a JSON report as the `repository-quality-report` artifact and publishes a summary in the Actions run.

## Interpreting external-link results

A successful HTTP response is recorded as a pass. A confirmed HTTP 404 or 410 fails the workflow. Access restrictions, rate limits, transient server responses and network failures are reported as warnings because automated checks cannot reliably distinguish a broken resource from a site that blocks automated clients.

A warning is not evidence that a reference is invalid. Review the destination manually where the reference is important to a technical or regulatory claim.

## Release checks

Before publishing a release:

- Review the current NIST, standards-body, UAE government and regulator references.
- Open and inspect each Office template in a compatible application.
- Confirm the workbook formulas, worksheet names, visible branding and document properties.
- Rebuild the downloadable ZIP from the exact five Office files in the repository.
- Confirm the ZIP contains those five files and no obsolete or duplicate versions.
- Review the latest successful quality-check run and its JSON artifact.
- Confirm that the release notes describe material changes and known limitations.

Automated checks do not establish technical correctness, regulatory applicability, cryptographic security, or fitness for a particular organisation. Human review and evidence-based validation remain necessary.
