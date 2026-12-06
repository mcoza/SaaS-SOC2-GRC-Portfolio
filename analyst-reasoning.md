# Analyst reasoning

Portfolio decision notes for ExampleDesk, based on synthetic records through November 30, 2026.

**Problem to solve:** Help management establish credible customer assurance without promising more than the evidence supports. These notes explain the reasoning modeled in the case study; the linked artifacts contain the underlying records and procedures.

## 1. Scope the examination around the business

Security and Availability address tenant data protection and service reliability. Include identity, deployment, hosting, recovery and support because they affect those commitments. A proposed carve-out does not remove responsibility for monitoring suppliers or implementing customer-side controls. Other Trust Services categories are not automatically necessary; privacy and contractual obligations still apply.

See [Business commitments](01-context-and-governance/project-overview.md) and [SOC 2 scope](01-context-and-governance/soc2-scope.md).

## 2. Test operation, not just policy

The 24-hour offboarding requirement is measurable: HR-02 took 31 hours, while the next modeled event took two after the workflow correction. For change management, passing tests do not excuse DEP-03's self-approval. An independent approval addresses a different risk. Require branch protection evidence and a subsequent approved deployment before closing F-02.

See [Control matrix](02-risk-and-controls/control-matrix.csv) and [Workpapers](03-assessment-and-evidence/assessment-workpapers.md).

## 3. Differentiate defects, false positives and evidence gaps

V-01's inventory and deadline support an overdue vulnerability finding; V-03's authenticated inventory and patch record support rejecting the stale banner result for that advisory. The missing WAF record, however, supports an evidence gap, not proof that logging failed. Request the actual export rather than prescribing a technical fix prematurely.

See [Source records E-06/E-07](03-assessment-and-evidence/source-records.md) and [Findings](04-remediation-and-validation/findings-register.csv).

## 4. Evaluate business impact, not just technical success

October availability meets the 99.9% target. The sampled restore meets RTO/RPO and integrity criteria, but the backup summary does not establish every job's effectiveness. Likewise, a repeat incident exercise meeting the escalation target supports scoped remediation, not a guarantee of future incident performance. R-03's lower provisional score reflects one verified fix, not proven vulnerability-program effectiveness.

See [Workpapers](03-assessment-and-evidence/assessment-workpapers.md) and [Risk register](02-risk-and-controls/risk-register.csv).

## 5. Treat supplier assurance as shared responsibility

CloudHost's fictional unmodified report does not resolve its July–October coverage gap or prove ExampleDesk's complementary controls. Request current assurance and validate IAM and recovery responsibilities before recommending approval. The less critical, substitutable SupportMail can receive proportionate review without treating its questionnaire as independent assurance.

Basis: [Vendor risk review](05-commercial-assurance/vendor-risk-review.md)

## 6. Keep customer claims within the evidence

An accurate questionnaire distinguishes policy requirements, observed operation and unresolved gaps. A blanket claim of independent change approval would contradict F-02. Route notification commitments to Legal and Security; disclose only authorized evidence. Commercial pressure does not justify unsupported assurance.

See [Customer questionnaire](05-commercial-assurance/customer-assurance.md) and [Audit support](05-commercial-assurance/audit-support.md).

## 7. Defer examination commitment until evidence is repeatable

Three issues remain open, two overdue. Retests do not erase October deviations or establish Type 2 operating effectiveness. Escalate overdue work, obtain supplier evidence by December 15 and complete the remaining criteria and system description. Management and the CPA must agree the scope and timing; internal readiness is not an audit opinion.

See [Readiness summary](04-remediation-and-validation/readiness-summary.md) and [Monitoring](06-continuous-compliance/monitoring.md).
