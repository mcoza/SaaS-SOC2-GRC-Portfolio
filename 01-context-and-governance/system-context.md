# System context

ExampleDesk hosts multi-tenant support tickets and attachments. Tenant administrators manage their users. Records may contain personal information; no payment card or health-data service is assumed.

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

ExampleDesk retains responsibility for its own configuration, access and monitoring. See [scope](soc2-scope.md) for carve-out and customer responsibilities; [vendor review](../05-commercial-assurance/vendor-risk-review.md) for dependencies. Logical design, not verified deployed infrastructure.
