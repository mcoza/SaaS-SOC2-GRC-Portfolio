# Audit support and evidence handoff

ExampleDesk | Internal readiness exercise | Not a real CPA request list

The independent service auditor determines actual examination procedures and sample selection. Management owns control operation, description and assertion. GRC coordinates requests, evidence quality, owners, follow-up and secure handoff.

| Mock request | Requested population / artifact | Evidence link | Handoff status |
|---|---|---|---|
| PBC-01 | Policy and quarterly review | E-01/02 | Prepared for reviewer |
| PBC-02 | Complete scoped October personnel event population | E-03, personnel-events.csv | Prepared; disclose historical exception F-01 |
| PBC-03 | Complete scoped October production deployments | E-05, deployment-events.csv | Prepared; F-02 open |
| PBC-04 | Four-source ingestion and review | E-07 | Partial; do not mark complete |
| PBC-05 | Supplier assurance | E-10 | Partial; F-05 open |
| PBC-06 | Backup and restore | E-08 | Prepared; scope one restore sample |

[Evidence request list](../03-assessment-and-evidence/evidence-request-list.csv) tracks owner, period, status and due date; [source records](../03-assessment-and-evidence/source-records.md) are synthetic input summaries. For actual handoff obtain complete immutable population exports, query/filter details, evidence timestamps, relevant approvals and redaction; restrict permissions. Maintain request version and record reviewer follow-ups.

## Sample walkthrough notes
For production change, owner explains request → PR → independent approval → CI test → deployment → rollback. Reconcile deployment IDs to PR/approval records; DEP-03 reveals self-approval and no emergency justification. Ask owner how branch protection and emergency change paths are enforced; obtain configuration and next deployment record. No actual interview performed. Document deviation, not a fabricated explanation. Auditor decides whether additional testing is needed.

Never backdate approvals, conceal exceptions or substitute a policy for operating evidence. October results stay in the readiness history even after retests. Actual observation period and audit plan remain unapproved.
