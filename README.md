# SaaS SOC 2 GRC Portfolio

**Commercial GRC, SOC 2 readiness, vendor risk and customer assurance**

ExampleDesk, a fictional B2B SaaS provider, is preparing for a future SOC 2 Type 2 examination covering Security and Availability. This case study uses synthetic records to demonstrate risk, control assessment and commercial assurance workflows. No actual audit or assurance report is claimed.

## Project approach

**Problem:** Enterprise customers need credible security and availability assurance, but policies, vendor reports and closed tickets alone do not establish that controls operate effectively.

**Approach:** I start with service commitments and business risks, translate selected SOC 2 criteria into testable controls, evaluate evidence against those requirements, and track gaps through remediation. I use the results to inform audit readiness, supplier decisions and customer responses.

[Analyst reasoning](analyst-reasoning.md) explains the decisions, alternatives and evidence limits behind this case study.

## At a glance — 2026-11-30

| Coverage | Results |
|---|---|
| Risk and controls | 8 risks · 12 representative controls · 15 evidence requests |
| October baseline | 6 ready within scope · 5 gaps · 1 insufficient-evidence result |
| Findings | 3 closed after scoped retests · 3 open (2 overdue) |
| Commercial assurance | 3 vendors reviewed · 1 critical supplier gap · customer questionnaire |
| Monitoring | Two reporting periods; readiness recommendation |

## Reviewer path

1. [Business and scope](01-context-and-governance/soc2-scope.md) — service boundary and SOC 2 context.
2. [Readiness summary](04-remediation-and-validation/readiness-summary.md) — findings and management decisions.
3. [Workpapers](03-assessment-and-evidence/assessment-workpapers.md) and [source evidence](03-assessment-and-evidence/source-records.md) — assessment basis.
4. [Vendor risk](05-commercial-assurance/vendor-risk-review.md) and [customer assurance](05-commercial-assurance/customer-assurance.md) — commercial workflows.

## Repository map

| Area | Supporting artifacts |
|---|---|
| [01 Governance](01-context-and-governance/) | [Overview](01-context-and-governance/project-overview.md), [architecture](01-context-and-governance/system-context.md), [scope](01-context-and-governance/soc2-scope.md), [RACI](01-context-and-governance/responsibility-matrix.md), [policy](01-context-and-governance/security-policy.md) |
| [02 Risk and controls](02-risk-and-controls/) | [Register](02-risk-and-controls/risk-register.csv), [scoring](02-risk-and-controls/risk-scoring.md), [control matrix](02-risk-and-controls/control-matrix.csv) |
| [03 Assessment](03-assessment-and-evidence/) | [Requests](03-assessment-and-evidence/evidence-request-list.csv), [assessment matrix](03-assessment-and-evidence/readiness-assessment.csv), [personnel events](03-assessment-and-evidence/personnel-events.csv), [deployments](03-assessment-and-evidence/deployment-events.csv) |
| [04 Remediation](04-remediation-and-validation/) | [Findings](04-remediation-and-validation/findings-register.csv), [tracker](04-remediation-and-validation/remediation-tracker.csv) |
| [05 Assurance](05-commercial-assurance/) | [Vendor review](05-commercial-assurance/vendor-risk-review.md), [questionnaire](05-commercial-assurance/customer-assurance.md), [audit support](05-commercial-assurance/audit-support.md) |
| [06 Monitoring](06-continuous-compliance/) | [Plan and results](06-continuous-compliance/monitoring.md) |

Business commitments → risks → controls → evidence → assessment → remediation → monitoring.

References: [AICPA Trust Services Criteria](https://www.aicpa-cima.com/resources/download/2017-trust-services-criteria-with-revised-points-of-focus-2022), [SOC 2 Description Criteria](https://www.aicpa-cima.com/resources/download/get-description-criteria-for-your-organizations-soc-2-r-report).
