# Customer security questionnaire

Draft ExampleDesk questionnaire for a fictional enterprise prospect, November 30, 2026.

| Customer question | Proposed accurate response | Evidence / status |
|---|---|---|
| Do you have a SOC 2 Type 2 report? | No. We are preparing for a future examination; scope and dates are not final. | [Readiness summary](../04-remediation-and-validation/readiness-summary.md) |
| Is MFA required for administrators? | Policy requires MFA for privileged workforce identities; our scoped review of three modeled admin identities found MFA enforced. Full service-account coverage was not assessed. | C-04, E-04 |
| How do you remove departed employees' access? | Policy requires removal within 24h. An internal readiness exercise found a late event; the workflow was corrected and a subsequent scoped event met the target. | C-03, F-01, E-13 |
| Are production changes independently approved? | Policy requires independent approval. A readiness review identified an exception and corrective work remains open. We cannot represent universal enforcement. | C-05, F-02 |
| Is customer data encrypted? | Selected tenant stores have encryption at rest and selected endpoints require TLS in the scenario. Broader flow and lifecycle verification is outside this assessment. | C-11, E-11 |
| What are availability/recovery targets? | Scenario commitment 99.9% monthly availability; internal RTO 8h/RPO 24h. One sampled restore achieved 3h and 8h; this is not a universal recovery guarantee. | C-08/09, E-08/09 |
| Do you assess suppliers? | Critical vendors are reviewed before onboarding and periodically; a current critical supplier assurance gap is being tracked. | C-10, F-05 |
| What is your incident notification timeline? | Notify according to applicable agreement and legal requirements. Security and Legal must confirm any specific proposed deadline before commitment. | C-12, policy |

## Request and approval

REQ-01 received Nov 25; drafted Nov 28; technical/legal approval pending Nov 30; due Dec 5. GRC drafts; Security verifies; Legal reviews commitments/disclosure; COO approves release. Retain approved version and delivery record.

Use approved summaries or restricted evidence under NDA; do not disclose raw logs, vulnerabilities, supplier reports or customer identifiers without authorization. Escalate unsupported answers and contractual promises. No response sent. See [scope](../01-context-and-governance/soc2-scope.md) for customer responsibilities.
