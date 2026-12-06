# Continuous compliance monitoring

Internal GRC monitoring plan and results for two ExampleDesk reporting periods.

| Domain | Cadence | Evidence / escalation |
|---|---|---|
| Governance/risk | Quarterly; material change | Policy review, risk owners, actions, overdue exceptions → COO |
| Access | Per event; quarterly admin review | HR/IAM reconciliation, MFA, approval → IT/Security |
| Changes | Per deployment; monthly exception review | Deployment population/approval → Engineering |
| Vulnerabilities | Weekly scan/monthly review | Inventory, validated findings, due dates and rescan → Engineering |
| Logs/IR | Daily ingestion, monthly review; annual exercise | Source completeness, incident/escalation records → Security |
| Availability/recovery | Monthly availability; daily backup; quarterly restore | SLA, capacity, restore evidence → Platform |
| Supplier | Annual critical; material change | Current assurance, complementary controls and open findings → Operations |
| Customer assurance | Per request | Approved responses, commitments and due dates → GRC/Legal |
| Evidence and remediation | Monthly | Missing evidence, overdue issues, closure proof → GRC/COO |

GRC maintains the [controls](../02-risk-and-controls/control-matrix.csv), [evidence requests](../03-assessment-and-evidence/evidence-request-list.csv) and [tracker](../04-remediation-and-validation/remediation-tracker.csv). CSV/Markdown simulate workflow, not Vanta/Drata administration. Investigate automated check failures before declaring control failure.

## Reporting results

| Measure | 2026-10-31 baseline | 2026-11-30 follow-up |
|---|---|---|
| Selected controls | 12 | 12 |
| Scoped ready without baseline deviation | 6 | 6 (October result; current period not fully tested) |
| Scoped remediation validated | 0 | 3 |
| Open confirmed/assurance gaps | 5 | 2 |
| Open insufficient-evidence issues | 1 | 1 |
| Findings open | 6 | 3 |
| Findings closed | 0 | 3 |
| Open overdue | 0 | 2 |
| Critical supplier gaps | 1 | 1 |
| WAF evidence | Missing | Still missing |
| Customer questionnaire | None | 1 draft; approval pending |

Corrective-action status only; November did not retest every control. Do not infer period-wide effectiveness.

## Change review

| Change | Control | Follow-up |
|---|---|---|
| Nov 10 HR notification | C-03 | Update narrative; retain E-13 |
| Nov 8 package patch | C-06 | Retain approval and rescan E-14 |
| Nov 20 escalation tree | C-12 | Retain E-15 |
| Proposed branch protection | C-05 | Obtain deployment/approval evidence; unverified |

Material cloud/scope change: reassess risks, data flows, vendors, control mapping and system description; notify CPA if applicable.

Next period: escalate F-02/F-04; obtain revised dates and recurring evidence; F-05 due Dec 15; finish remaining criteria before CPA period. [Readiness summary](../04-remediation-and-validation/readiness-summary.md).
