# Third-party risk and supplier assurance

ExampleDesk | Review 2026-10-31; status 2026-11-30 | C-10 / CC9.2 / R-06

All supplier names, documents and dates are fabricated. No real SOC reports, auditor opinions or DPAs are supplied. Assess criticality based on data access, business dependence and substitutability; review before onboarding and annually for critical vendors, after significant changes for all.

| Vendor | Service / data | Tier | Evidence reviewed (fictional) | Disposition |
|---|---|---|---|---|
| VND-01 CloudHost | Managed infrastructure/DB; tenant data; outage dependency | Critical | Summary of SOC 2 Type 2 Security + Availability period Jan–Jun 2026; scoped hosting service; unmodified opinion in synthetic abstract; no relevant exceptions noted; gap Jul–Oct; customer access and backup controls listed | Conditional recommendation; F-05 open; no risk acceptance |
| VND-02 NotifyCloud | Transactional messages; minimal contact data; delivery dependency | High | Synthetic Type 2 Security + Availability period Oct 2025–Sep 2026; relevant delivery service in scope; unmodified opinion in synthetic abstract; no relevant exceptions noted; customer API-key restriction required | Scoped review complete; confirm future CSOC treatment with CPA |
| VND-03 SupportMail | Support mailbox/contact details; alternate workflow available | Moderate | Questionnaire and DPA summary dated Oct 2026; MFA and retention described; no independent report provided | Recommend scoped approval subject to Operations/Legal review; do not equate questionnaire to attestation |

## VND-01 detailed review
Request current report or bridge information covering gap, report scope and service locations, opinion/exceptions, subservice treatment, customer controls, incident notification, continuity, data handling and termination terms. A bridge letter is management representation, not equivalent to independent period testing. Existing summary is relevant but stale for the current review. Cloud physical security/resilience is a proposed CSOC; ExampleDesk monitors supplier. CloudHost CUECs require ExampleDesk to manage IAM and backups: C-04/E-04 supports named admin MFA; C-08/E-08 supports one restore, but full applicability and ongoing operation not established.

F-05: Operations owner, due 2026-12-15. Obtain updated evidence, map CUECs to owners and controls, verify coverage, assess outstanding risk and route COO decision if unresolved. Existing service use is scenario baseline, not approved new procurement. No formal acceptance or renewed contract represented.

## Workflow
Inventory → criticality → questionnaire/assurance → scope, period, opinion and exception review → complementary-control mapping → findings/treatment → authorized procurement/risk decision → periodic reassessment. Escalate missing or contradictory evidence. Use [findings register](../04-remediation-and-validation/findings-register.csv) and [tracker](../04-remediation-and-validation/remediation-tracker.csv).
