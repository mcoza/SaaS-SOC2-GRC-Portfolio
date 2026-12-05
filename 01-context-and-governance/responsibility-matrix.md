# Responsibility matrix

R = performs; A = accountable; C = consulted; I = informed. Fictional roles.

| Activity | COO | GRC | Security | IT/HR | Engineering | Platform | Operations | Legal |
|---|---|---|---|---|---|---|---|---|
| Scope and audit readiness | A | R | C | I | C | C | C | C |
| Risk register and reporting | A | R | C | C | C | C | C | I |
| Policy lifecycle | A | R | C | C | C | C | C | C |
| Workforce access | I | C | C | A/R | I | I | I | I |
| Privileged access/monitoring/IR | I | C | A/R | C | C | C | I | C |
| Production change/vulnerabilities | I | C | C | I | A/R | C | I | I |
| Recovery and availability | I | C | C | I | C | A/R | I | I |
| Vendor diligence | A | R | C | I | C | C | R | C |
| Customer assurance | A | R | C | I | C | C | C | C |
| Evidence and internal testing | A | R | C | C | C | C | C | I |
| Corrective action closure | A | R | C | C | C | C | C | I |
| Risk acceptance / exceptions | A | C | C | I | C | C | C | C |

Control owners produce evidence and implement fixes; GRC coordinates and evaluates evidence with senior review. GRC must not self-approve its own corrective work; senior Security/COO reviews closure. Business risk owners are assigned in [risk register](../02-risk-and-controls/risk-register.csv). COO approves time-limited risk acceptance with rationale and compensating controls; legal reviews contractual/privacy implications. Independent CPA owns examination judgments, not internal GRC. No simulated role approval represents a real signature.
