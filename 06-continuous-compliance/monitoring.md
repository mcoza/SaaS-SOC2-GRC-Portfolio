# Continuous compliance monitoring

ExampleDesk | Internal GRC | Scenario plan and two reporting periods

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

GRC maintains the [control matrix](../02-risk-and-controls/control-matrix.csv), [request list](../03-assessment-and-evidence/evidence-request-list.csv) and [tracker](../04-remediation-and-validation/remediation-tracker.csv). A tool such as Drata or Vanta could centralize these records, but this exercise uses CSV and Markdown; no platform administration experience claimed. Automated check failure is investigated, not automatically treated as a control failure.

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

This is a corrective-action status report, not a November retest of every control. Do not report 9/12 operating effectively over a period. See [workpapers](../03-assessment-and-evidence/assessment-workpapers.md), [readiness summary](../04-remediation-and-validation/readiness-summary.md).

## Change and follow-up
Nov 10 HR notification change impacts C-03; update workflow/control narrative and retain E-13. Nov 8 fictional package patch impacts C-06; retain change approval and rescan E-14. Nov 20 escalation contact change affects C-12; retain E-15. Proposed branch protection for C-05 remains unverified. If a cloud service or scope changes, review risk, data flows, vendor dependencies, control mapping and system description; notify auditor if applicable.

Next month: escalate F-02/F-04; request revised due dates; obtain vendor assurance by Dec 15; collect recurring evidence; complete unassessed criterion coverage before a CPA period is agreed. No new scope required for this educational case.
