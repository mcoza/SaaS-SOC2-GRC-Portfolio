# Customer assurance and questionnaire exercise

ExampleDesk | Fictional enterprise prospect | Draft responses as of 2026-11-30. GRC drafts; Security verifies technical claims; Legal reviews commitments and disclosure; COO approves external release. No actual response sent.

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

Do not send raw internal logs, vulnerability details, vendor reports or customer identifiers without authorization. Provide approved summaries or restricted evidence under NDA where appropriate; route unsupported answers or contractual promises to owners rather than guessing. A public readiness exercise does not create a SOC 2 report or certify a company.

## Request tracking
REQ-01 questionnaire received Nov 25; draft Nov 28; technical/legal approval pending Nov 30; proposed due Dec 5. Owner GRC; route open items to Security/Legal. Record approved version and delivery only when approved. Customer responsibilities include managing tenant users and protecting credentials; see [scope](../01-context-and-governance/soc2-scope.md).
