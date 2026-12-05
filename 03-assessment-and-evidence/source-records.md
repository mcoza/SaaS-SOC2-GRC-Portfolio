# Synthetic evidence packet

All records and dates are fictional, representing separate source types and custodians, not live exports or real approvals. Evidence IDs correspond to [request list](evidence-request-list.csv). Review completeness, provenance, relevant scope, period, reliability and conflicting records before concluding. Actual evidence should be retained with export query/filters, timestamps, read-only originals and access restrictions.

## E-01 — Governance
Policy register: POL-01 v1.0, scenario COO approval 2026-10-01, owner Security, review due 2027-10-01. Quarterly leadership meeting 2026-10-29: COO reviewed risk register, assigned owners, requested audit readiness update by Nov 30. Meeting action GOV-01 assigned GRC. Training completion not evidenced in this packet.

## E-02 — Risk review
Risk workshop 2026-10-01 identifies R-01–08. Oct 29 minutes confirm eight owners/treatment assignments, escalation of unresolved critical issues and next review Jan 2027. [Risk register](../02-risk-and-controls/risk-register.csv) is the derived management record. No formal acceptance recorded.

## E-03 — Personnel events
HR event ledger: HR-01/02/03 are the complete modeled October population of production-relevant personnel events. IAM audit/ticket records supply timestamps in [personnel-events.csv](personnel-events.csv). IAM-103 includes removal of prior-role privilege and approved new role; IAM-102 disables all scoped workforce sessions and accounts at recorded time. Export dates Oct 31. Compare HR effective times to IAM completion, and approvals to grants.

## E-04 — Privileged access
Privileged inventory 2026-10-31: ADMIN-01 Platform read/write, ADMIN-02 Engineering deployment, ADMIN-03 Security read-only monitoring; all three scoped identities have owner approval, MFA enforced and last successful MFA event Oct 30–31. Review signed by Security Lead Oct 28; no active exception. Service accounts and other tenant roles not assessed.

## E-05 — Production changes
CI/CD ledger Oct 31: DEP-01–04 complete modeled production deployment population; PR/CI records joined in [deployment-events.csv](deployment-events.csv). All tests pass and rollback recorded; approvals shown separately by identity/time. No emergency declarations in change register.

## E-06 — Vulnerability review
Synthetic scanner summary 2026-10-31 and independent asset/version inventory; fictional advisories, not real CVEs.

| Record | Asset / first seen | Scanner result | Corroboration / status |
|---|---|---|---|
| V-01 | APP-01 / Sep 25 | High, LAB-APP-01 | Auth inventory build 1.2; fictional fixed build 1.3; open Oct 31; target Oct 25 |
| V-02 | API-01 / Oct 12 | Medium, LAB-API-02 | Auth inventory vulnerable; assigned ticket, treatment in progress, not yet due under approved 60-day medium target |
| V-03 | WEB-01 / Oct 15 | High, LAB-WEB-03 | Unauthenticated banner old; auth inventory and approved patch record show fictional fixed build; false positive for advisory |

Weekly scanner schedule record: October runs 2, 9, 16, 23, 30. Monthly review signed Oct 31. No actual scan or patch is claimed.

## E-07 — Logging
Required sources: identity auth, cloud audit, application admin, WAF. Oct 31 10:00Z export: auth last event 09:55Z, cloud 09:57Z, app admin 09:43Z; WAF row missing. October review ticket LOG-01 signed but notes WAF export not supplied. November request LOG-02 unanswered for WAF; no current complete four-source evidence. This is evidence insufficiency, not proof WAF logging disabled.

## E-08 — Backup and recovery
Backup job ledger Oct 1–31: 31 scheduled daily jobs, 31 reported success (aggregate summary; individual job rows not supplied). Sample RT-01 Oct 18: snapshot 00:00Z; simulated disruption 08:00Z; restore complete 11:00Z; expected/actual checksum equal; application owner verifies sample ticket retrieval. RTO 3h vs 8h; data age 8h vs RPO 24h. Single dataset only; not a full failover exercise.

## E-09 — Availability
October has 44,640 minutes. Monitoring record shows 20 minutes unplanned downtime (no excluded minutes); peak capacity 72%; dashboard review signed Oct 31. Uptime = (44,640–20)/44,640 = 99.9552%, above 99.9% target; capacity below 80% alert threshold. No claim about other months.

## E-10 — Supplier assurance
See [vendor review](../05-commercial-assurance/vendor-risk-review.md) for three fictional vendor packages and missing evidence. No genuine supplier SOC report reproduced or claimed.

## E-11 — Data handling
Oct 31 inventory: tenant DB and attachment store both marked confidential; configuration summary: encryption at rest enabled on both, private storage, scoped app service-role access; app and API endpoints require TLS, HTTP redirects to HTTPS. Selected settings match policy. No test of every data flow, key rotation or deletion lifecycle.

## E-12 — Incident exercise
Oct 24 tabletop: scenario alert 09:00Z, severity assigned 09:20Z, designated escalation 10:15Z (75min), recovery decision 11:00Z, lessons logged 11:30Z. Outdated contact list delayed escalation; no real incident or customer notification.

## E-13 — Access retest
Nov 10 workflow change IAM-201 adds automated HR notification and assigned backup owner; senior review recorded Nov 10. Independent next modeled leaver HR-04 effective Nov 12 09:00Z, IAM disable 11:00Z, all scoped sessions revoked. 2h vs 24h. One event is not proof of period-wide effectiveness.

## E-14 — Vulnerability retest
Nov 8 change CHG-201 approved and deployed on APP-01 to fictional build 1.3. Same scoped authenticated rescan no longer reports LAB-APP-01; inventory confirms build; ticket closed after reviewer check Nov 8. SLA exception in October remains historical. V-02 remains assigned/in progress.

## E-15 — Incident retest
Nov 20 contact tree revision and reviewer approval. Nov 22 tabletop alert 09:00Z, severity 09:10Z, designated escalation 09:35Z (35min), recovery decision 10:30Z and lessons 11:00Z. Target met for retest exercise; no guarantee of future response.
