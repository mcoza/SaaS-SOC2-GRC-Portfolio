# SOC 2 scope

Draft management scope for the ExampleDesk hosted ticketing platform, November 30, 2026.

## Proposed examination

| Scope decision | Rationale |
|---|---|
| Security (CC1–CC9) | Protect customer data and service infrastructure |
| Availability (A1) | Support reliability commitments |
| Other categories | Confidentiality, Processing Integrity and Privacy not added; contractual/privacy obligations and Security data-handling controls still apply |
| Included | Production, workforce identity, relevant HR events, development, monitoring, backup and support |
| Excluded | Payroll and unrelated office systems unless supporting scoped controls |
| Timing | Provisional Jan–Mar 2027; subject to readiness and CPA agreement |

[System context](system-context.md) identifies infrastructure, software, people, procedures and data.

Type 1 addresses system description and suitability of control design at a date; Type 2 additionally addresses operating effectiveness over a period. October assessments and November retests are readiness activities, outside the proposed examination period. Management owns description and assertion; the independent CPA determines examination procedures and reports.

## Subservice organizations and complementary controls

Propose carve-out for CloudHost and NotifyCloud where their controls are necessary. Describe dependencies and relevant complementary subservice organization controls (CSOCs), while retaining ExampleDesk's monitoring responsibility. Confirm final treatment with the CPA, including whether SupportMail qualifies as a subservice organization.

| Assumed control | Party | ExampleDesk response |
|---|---|---|
| Physical security and underlying resilience | CloudHost (CSOC) | Review assurance and exceptions |
| Notification infrastructure security/availability | NotifyCloud (CSOC, if relied upon) | Review assurance and metrics |
| Manage tenant users and remove departed users | Customer (CUEC) | Document onboarding responsibilities; enforce platform controls |
| Protect credentials and report suspected misuse | Customer (CUEC) | Provide security guidance and response channel |

See [supplier review](../05-commercial-assurance/vendor-risk-review.md). A full system description requires actual commitments, requirements, components, relevant incidents and changes, criteria and complementary controls. This excerpt does not establish complete criteria coverage or a formal assertion.

References: [Trust Services Criteria](https://www.aicpa-cima.com/resources/download/2017-trust-services-criteria-with-revised-points-of-focus-2022), [Description Criteria](https://www.aicpa-cima.com/resources/download/get-description-criteria-for-your-organizations-soc-2-r-report).
