# Readiness assessment workpapers

October 2026 baseline; retests through 2026-11-30. Internal readiness review of synthetic evidence.

## Method

1. Compare control design to risk and selected Trust Services Criteria using the [control matrix](../02-risk-and-controls/control-matrix.csv).
2. Reconcile relevant population, period, identifiers, completeness and owner records in the [source evidence](source-records.md) and [request list](evidence-request-list.csv).
3. Record results in the [assessment matrix](readiness-assessment.csv). Ready = no observed exception within scope; gap = supported deviation; insufficient evidence = no supported conclusion.
4. Assign findings, validate corrective evidence independently and escalate overdue work.

Examine records only; CPA determines actual procedures and sampling.

## Results

| WP / Control | Test and population | Evidence | Result / judgment |
|---|---|---|---|
| WP-01 / C-01 | Examine 1 policy approval and 1 quarterly meeting | E-01 | Owner, approval, next review and actions present; training unassessed |
| WP-02 / C-02 | Reconcile 8/8 risk owners and treatments to meeting record | E-02 | Assigned and reviewed; no claim of full risk completeness |
| WP-03 / C-03 | All 3 modeled personnel events; compare effective, approval and IAM times; verify mover removal | E-03 | HR-01 approved before grant; HR-03 approved and old role removed; HR-02 31h vs 24h → F-01; E-13 2h retest passes |
| WP-04 / C-04 | All 3 modeled admin identities vs approval, MFA and review | E-04 | 3/3 match; no service-account coverage |
| WP-05 / C-05 | All 4 modeled deployment events, independent approvals before release, tests and rollback | E-05 | DEP-03 self-approved; 3/4 pass → F-02; no retest |
| WP-06 / C-06 | All 3 selected scan records and weekly runs; validate asset/version and due date | E-06 | V-01 confirmed overdue 6 days at Oct 31; V-02 medium in progress; V-03 false positive; F-03; E-14 verified fix |
| WP-07 / C-07 | Four required sources vs ingestion/review records | E-07 | 3 sources current; WAF not supplied → F-04 insufficient evidence; request export, do not claim collector failed |
| WP-08 / C-08 | Aggregate 31-job summary and one sampled restore record | E-08 | 31/31 reported success in summary; individual job records not verified; 3h RTO and 8h RPO, integrity pass; not all datasets |
| WP-09 / C-09 | One monthly availability/capacity review | E-09 | 99.9552% vs 99.9%; peak 72% vs 80%; no exception |
| WP-10 / C-10 | All 3 modeled vendors; assurance scope, dates, exceptions and customer obligations | E-10 | Critical CloudHost coverage gap and complementary controls unverified → F-05; no acceptance |
| WP-11 / C-11 | 2 stores and 2 endpoints compared to inventory/policy | E-11 | Scoped encryption and access settings match; no claim of all flows |
| WP-12 / C-12 | Initial and repeat tabletop timelines vs escalation target | E-12/15 | 75min vs 60 → F-06; 35min retest passes; no live incident |

Baseline: 6 scoped-ready, 5 gaps, 1 insufficient-evidence result. Three scoped retests pass; two gaps and one evidence issue remain. Historical deviations retained; no claim of complete criteria coverage or period-wide effectiveness.

See [Findings](../04-remediation-and-validation/findings-register.csv) and [Corrective actions](../04-remediation-and-validation/remediation-tracker.csv).
