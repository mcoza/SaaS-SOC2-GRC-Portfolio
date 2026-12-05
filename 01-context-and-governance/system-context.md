# System context

ExampleDesk operates a multi-tenant ticketing platform. Customers submit support tickets and attachments; tenant administrators manage their own users. No payment card processing or health-data service is assumed. Ticket content and contact details may contain personal information; legal/privacy obligations remain applicable.

```text
Customers / tenant administrators
          |
       HTTPS
          v
Cloud edge / WAF -> SaaS application / API -> Tenant database
                            |                -> Object storage
                            |                -> Backup vault
                            v
                      Application logs
Workforce -> SSO/MFA -> approved admin paths -> production
Engineering -> Git / CI-CD -> approved deployments -> production
Auth / cloud audit / app admin / WAF -> centralized monitoring
Support staff -> restricted support console -> authorized tenant access
Cloud hosting, support mail and notification suppliers -> service dependencies
```

| Component | In-scope responsibilities | Key data |
|---|---|---|
| Cloud account, VPC, edge/WAF, app/API | Platform/Engineering | Requests, configurations, logs |
| Managed DB and object store | Platform | Ticket records, attachments |
| Workforce identity and HR workflow | IT/HR; Security | Workforce identity, approvals |
| Git and CI/CD | Engineering | Code, deployment approvals |
| Monitoring and backup | Security/Platform | Events, encrypted snapshots |
| Support console and supplier connections | Operations | Customer contact and support records |

External supplier services are identified in [vendor review](../05-commercial-assurance/vendor-risk-review.md); ExampleDesk retains responsibility for its own configurations, access and monitoring. [Scope](soc2-scope.md) describes carve-out and customer responsibilities. This is a logical system description excerpt, not proof of deployed infrastructure.
