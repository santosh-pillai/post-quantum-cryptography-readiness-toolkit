# Assessment Scoring and Interpretation

## Purpose

This guide explains how to summarise responses to the Enterprise PQC Readiness Assessment. The scoring method is an internal management aid created for this toolkit. It is not a NIST maturity model, industry benchmark, certification or compliance rating.

## Response scale

| Score | Response | Interpretation |
|---|---|---|
| 0 | Not in place | No defined process or capability is evidenced |
| 1 | Informal or limited | Activity exists but is inconsistent, narrow or dependent on individuals |
| 2 | Partly implemented | A documented approach exists but implementation or coverage is incomplete |
| 3 | Implemented and evidenced | The approach is implemented and supported by current evidence |
| N/A | Not applicable | Excluded with a documented rationale |
| Unknown | Not confirmed | The organisation cannot provide sufficient information |

An Unknown response should remain visible in reporting. Do not convert it to zero, and do not treat it as evidence of readiness.

## Calculating an indicative score

Calculate the indicative score using only questions that have been rated from 0 to 3:

**Indicative score = points achieved / maximum points for rated questions x 100**

The maximum points for rated questions equal the number of questions assigned a score from 0 to 3, multiplied by three.

Exclude approved N/A questions from the calculation. Exclude Unknown questions from the score calculation as well, but keep them visible as unanswered information gaps. Do not assign a score where there are no rated questions.

Because Unknown responses are excluded from the score, a score on its own can overstate readiness when evidence coverage is incomplete. Report assessment coverage alongside the score:

**Assessment coverage = questions rated from 0 to 3 / all questions excluding approved N/A x 100**

Show the number of Unknown responses and the coverage percentage next to the score. Where Unknown responses remain, describe the score as provisional. The organisation should define an appropriate minimum coverage threshold before assigning an overall maturity label; this toolkit does not prescribe a universal threshold.

## Suggested interpretation bands

These bands are suggested for this toolkit only. They are not NIST-defined levels or external benchmarks.

| Score | Suggested label | Management interpretation |
|---|---|---|
| 0 to 24% | Initial | Establish ownership, scope and a discovery plan |
| 25 to 49% | Developing | Improve inventory, evidence and risk assessment |
| 50 to 74% | Progressing | Validate coverage, resolve supplier dependencies and plan migration |
| 75 to 100% | More established | Test migration assumptions and maintain governance |

Do not assign a maturity label from the score alone when assessment coverage is low or material Unknown responses remain. Report the score, coverage, evidence confidence and important gaps together.

## Review results by domain

Report each domain separately:
- Governance and accountability.
- Business information and service context.
- Cryptographic discovery.
- Risk assessment and prioritisation.
- Supplier and technology readiness.
- Architecture and cryptographic agility.
- Migration planning and assurance.
- Ongoing governance.

A single organisation-wide score can hide an important weakness. For example, a strong governance score does not compensate for an unknown cryptographic dependency in a critical service.

## Evidence quality

Use a separate evidence confidence label:

| Confidence | Meaning |
|---|---|
| Verified | Supported by current configuration, product documentation or test evidence |
| Corroborated | Supported by more than one credible source but not directly tested |
| Declared | Based on an owner or supplier statement without independent confirmation |
| Unknown | Evidence is missing, outdated or contradictory |

Evidence confidence is not the same as a readiness score or risk rating.

## Reporting the result

The report should include:
- Assessment scope and exclusions.
- Number of questions answered and not answered.
- Number and percentage of Unknown responses.
- Assessment coverage and score by domain.
- Evidence confidence and material limitations.
- High-priority findings.
- Decisions and resources required.
- Owners and target dates for corrective actions.

## Escalation

Escalate a finding when it affects a critical business service, long-lived sensitive information, a critical supplier, a trust or signature workflow, or a system with no clear migration path. Escalate unknowns where the potential impact is material.

## Use with professional judgement

The score should not be used to compare organisations without a consistent scope and evidence method. It should not be used to predict the arrival of a cryptographically relevant quantum computer. It should not be used as a statement that the organisation is quantum-safe.

**Author:** Santosh Pillai  
**Website:** https://santoshpillai.com  
**LinkedIn:** https://www.linkedin.com/in/santhoshk1/
