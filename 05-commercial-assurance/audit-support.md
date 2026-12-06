# Audit support and evidence handoff

Mock CPA request list for an internal readiness exercise. CPA selects procedures and samples; management owns controls, description and assertion; GRC coordinates evidence.

| Mock request | Requested population / artifact | Evidence link | Handoff status |
|---|---|---|---|
| PBC-01 | Policy and quarterly review | E-01/02 | Prepared for reviewer |
| PBC-02 | Complete scoped October personnel event population | E-03, personnel-events.csv | Prepared; disclose historical exception F-01 |
| PBC-03 | Complete scoped October production deployments | E-05, deployment-events.csv | Prepared; F-02 open |
| PBC-04 | Four-source ingestion and review | E-07 | Partial; do not mark complete |
| PBC-05 | Supplier assurance | E-10 | Partial; F-05 open |
| PBC-06 | Backup and restore | E-08 | Prepared; scope one restore sample |

[Request list](../03-assessment-and-evidence/evidence-request-list.csv) tracks owner, period, due date and status. [Source records](../03-assessment-and-evidence/source-records.md) are synthetic summaries. Actual handoff requires immutable population exports, filters, timestamps, approvals, redaction, restricted access and request/version tracking.

## Production change walkthrough

Request → PR → independent approval → CI test → deployment → rollback. Reconcile deployment IDs to approval records: DEP-03 self-approved without emergency justification. Ask owner about branch protection and emergency changes; obtain configuration and subsequent deployment evidence. No actual interview. Retain the exception; auditor determines further testing.

Do not backdate approvals, conceal deviations or substitute policy for operating evidence. Observation period and audit plan remain unapproved.
