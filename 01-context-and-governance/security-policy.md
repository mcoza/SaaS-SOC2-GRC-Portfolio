# Security policy and control requirements

ExampleDesk security policy POL-01, version 1.0. Security owns the policy, with simulated COO approval on October 1, 2026. Review annually or after a material change.

Scope: hosted service and supporting people, processes and systems. Frequencies and thresholds are company requirements, not universal SOC 2 mandates.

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

Exceptions require affected requirement, owner, justification, risk, compensating controls, COO approval, expiry and review date. Expired or unapproved exceptions are invalid.

Policy owner maintains acknowledgments, training, changes and exceptions. Training effectiveness is outside the assessment scope. Approval/oversight: E-01 in [source records](../03-assessment-and-evidence/source-records.md).
