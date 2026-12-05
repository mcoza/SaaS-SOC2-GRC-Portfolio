# Security policy and control requirements

ExampleDesk | POL-01 | v1.0 | scenario approval COO 2026-10-01 | owner Security | review annually or material change

Scope: hosted service and supporting people, processes and systems. Requirements are company-specific assumptions; SOC 2 does not prescribe these exact frequencies or thresholds.

| Domain | Requirement | Control |
|---|---|---|
| Governance | Approved policy, assigned owners, quarterly leadership review of risk and deficiencies | C-01/02 |
| Access | Approval before grant; workforce leavers disabled within 24h; quarterly admin review and MFA | C-03/04 |
| Changes | Independent approval and test before deployment; documented emergency reason and retrospective approval within one business day; rollback plan | C-05 |
| Vulnerability | Weekly scan; monthly review; confirmed high corrected within 30 calendar days, medium within 60 calendar days, or approved exception | C-06 |
| Logging | Four required sources current within 24h; documented monthly review | C-07 |
| Recovery | Daily backups; quarterly sampled restore; RTO 8h/RPO 24h | C-08 |
| Availability | Review 99.9% monthly commitment and 80% capacity threshold | C-09 |
| Suppliers | Due diligence before onboarding; critical review annually or material change; validate complementary controls | C-10 |
| Data | Inventory/classify tenant records; encryption at rest/in transit, restricted storage and access | C-11 |
| Incident response | Annual exercise and after significant change; exercise escalation within 60min; recovery and lessons documented | C-12 |

Exceptions: record requirement, owner, justification, risk, compensating controls, COO approval, expiry and review date; expired or unapproved exceptions are not accepted. Policy owner obtains acknowledgment and training records, reviews policy changes, and tracks exceptions. Training and acknowledgment are part of the broader governance program; effectiveness is not tested in this scoped case.

Approval/oversight evidence: E-01 in [source records](../03-assessment-and-evidence/source-records.md).
