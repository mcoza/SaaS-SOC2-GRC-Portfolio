# Third-party risk and supplier assurance

ExampleDesk review of C-10 (CC9.2) and R-06, conducted October 31, 2026, with status as of November 30.

Assess criticality by data access, dependency and substitutability. Review before onboarding, annually for critical vendors and after significant changes. Supplier names and evidence summaries are fictional.

| Vendor | Service / data | Tier | Evidence reviewed (fictional) | Disposition |
|---|---|---|---|---|
| VND-01 CloudHost | Managed infrastructure/DB; tenant data; outage dependency | Critical | Summary of SOC 2 Type 2 Security + Availability period Jan–Jun 2026; scoped hosting service; unmodified opinion in synthetic abstract; no relevant exceptions noted; gap Jul–Oct; customer access and backup controls listed | Conditional recommendation; F-05 open; no risk acceptance |
| VND-02 NotifyCloud | Transactional messages; minimal contact data; delivery dependency | High | Synthetic Type 2 Security + Availability period Oct 2025–Sep 2026; relevant delivery service in scope; unmodified opinion in synthetic abstract; no relevant exceptions noted; customer API-key restriction required | Scoped review complete; confirm future CSOC treatment with CPA |
| VND-03 SupportMail | Support mailbox/contact details; alternate workflow available | Moderate | Questionnaire and DPA summary dated Oct 2026; MFA and retention described; no independent report provided | Recommend scoped approval subject to Operations/Legal review; do not equate questionnaire to attestation |

## VND-01 — outstanding critical gap (F-05)

Request current report or bridge information, scope/locations, opinion/exceptions, subservice treatment, complementary controls, incident notification, continuity, data handling and termination terms. A bridge letter is management representation, not independent testing. Existing coverage is relevant but stale.

Cloud physical security/resilience is a proposed CSOC. CloudHost CUECs require ExampleDesk IAM and backup controls: C-04/E-04 supports named admin MFA; C-08/E-08 supports one restore. Full applicability and recurring effectiveness remain unverified.

Operations owns the follow-up, due December 15, 2026. Obtain evidence, map CUECs to owners, validate coverage and route unresolved risk to the COO. Conditional recommendation only; no approved renewal or risk acceptance.

Workflow: inventory → tier → assurance review → complementary controls → findings/treatment → authorized decision → reassessment.

See [Findings](../04-remediation-and-validation/findings-register.csv) and [Tracker](../04-remediation-and-validation/remediation-tracker.csv).
