# System context

ExampleDesk hosts multi-tenant support tickets and attachments. Tenant administrators manage their users. Records may contain personal information; no payment card or health-data service is assumed.

```mermaid
flowchart TD
    Customers["Customers / tenant administrators"] --> HTTPS["HTTPS"]
    HTTPS --> Edge["Cloud edge / WAF"]
    Edge --> App["SaaS application / API"]
    App --> DB["Tenant database"]
    App --> Storage["Object storage"]
    App --> Backup["Backup vault"]
    App --> Logs["Application logs"]
    Workforce["Workforce"] --> SSO["SSO / MFA"]
    SSO --> Admin["Approved admin paths"]
    Admin --> Prod["Production"]
    Engineering["Engineering"] --> CI["Git / CI-CD"]
    CI --> Deploy["Approved deployments"]
    Deploy --> Prod
    Events["Auth, cloud audit, app admin and WAF events"] --> Monitor["Centralized monitoring"]
    Staff["Support staff"] --> Console["Restricted support console"]
    Console --> Tenant["Authorized tenant access"]
    Suppliers["Cloud hosting, support mail and notification suppliers"] --> Dependencies["Service dependencies"]
```

| Component | In-scope responsibilities | Key data |
|---|---|---|
| Cloud account, VPC, edge/WAF, app/API | Platform/Engineering | Requests, configurations, logs |
| Managed DB and object store | Platform | Ticket records, attachments |
| Workforce identity and HR workflow | IT/HR; Security | Workforce identity, approvals |
| Git and CI/CD | Engineering | Code, deployment approvals |
| Monitoring and backup | Security/Platform | Events, encrypted snapshots |
| Support console and supplier connections | Operations | Customer contact and support records |

ExampleDesk retains responsibility for its own configuration, access and monitoring. See [scope](soc2-scope.md) for carve-out and customer responsibilities; [vendor review](../05-commercial-assurance/vendor-risk-review.md) for dependencies. Logical design, not verified deployed infrastructure.
