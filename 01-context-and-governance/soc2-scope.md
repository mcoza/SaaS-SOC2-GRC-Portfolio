# SOC 2 scope and examination context

ExampleDesk hosted ticketing platform | Draft management scope | 2026-11-30

Security (Common Criteria CC1–CC9) and Availability (A1) are proposed because customers rely on protection and reliable operation. Confidentiality, Processing Integrity and Privacy are not proposed as additional categories in this exercise; exclusion does not remove contractual, privacy or security obligations. Relevant encryption/data-handling controls remain within Security scope.

The [system context](system-context.md) identifies infrastructure, software, people, procedures and data. Production and the supporting identity, development, monitoring, backup and support processes are included. Corporate payroll and unrelated office systems excluded unless they support scoped controls; HR personnel events relevant to access are included.

## Report type and boundary
Type 1 addresses description and suitability of control design at a specified date; Type 2 additionally addresses operating effectiveness over a specified period. Management owns the system description and assertion; an independent CPA service auditor determines scope, tests and reports. This project is internal readiness work, not either report. October baseline and November retests are preparation only, outside the provisional future period (Jan–Mar 2027, subject to readiness and CPA agreement).

Proposed carve-out for CloudHost infrastructure services and NotifyCloud notification delivery where their controls are necessary: their controls are outside ExampleDesk's examination scope, but their services, relevant assumed complementary subservice organization controls (CSOCs) and ExampleDesk's monitoring remain described. Confirm final treatment with CPA. SupportMail is a vendor dependency; assess whether it meets the subservice definition before finalizing.

| Assumed complementary control | Responsible party | ExampleDesk response |
|---|---|---|
| Data-center physical security and underlying service resilience | CloudHost (CSOC) | Review relevant supplier assurance and exceptions |
| Notification infrastructure security/availability | NotifyCloud (CSOC, if relied upon) | Review scoped assurance and service metrics |
| Customer manages tenant users and removes departed users | Customer (CUEC) | Document in onboarding and questionnaire; provider enforces platform access controls |
| Customer protects own credentials and reports suspected misuse | Customer (CUEC) | Provide security guidance and response channel |

A complete system description must address actual commitments, requirements, system components, relevant incidents and changes, criteria, and complementary controls, as applicable. This is a scoped excerpt, not management's formal assertion. Selected control coverage does not mean all CC or A1 requirements have been assessed.

References: [AICPA Trust Services Criteria](https://www.aicpa-cima.com/resources/download/2017-trust-services-criteria-with-revised-points-of-focus-2022), [Description Criteria](https://www.aicpa-cima.com/resources/download/get-description-criteria-for-your-organizations-soc-2-r-report).
