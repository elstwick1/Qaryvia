# Multi-Repository & Domain Strategy

**Status: Proposed; repo/domain names are candidates, not confirmed.**

## Principles
- One repo per independently deployable product, service or substantial business unit.
- Parent repo Qaryvia is governance, venture docs, portfolio map and standards—not automatically the production application.
- Custom domains/subdomains are product entry points; repositories remain separate.
- Shared code/design/API contracts should be versioned deliberately.
- Avoid runtime coupling across repos unless required.
- No domain purchase, DNS change or deployment without approval.

## Suggested repos and domain roles
| Repo | Responsibility | Domain candidate |
|---|---|---|
| qaryvia | Parent docs, portfolio governance | parent brand domain, TBD |
| qaryvia-web | Parent public website | www.parent-domain |
| qaryvia-distribution | yangkat.id content, campaigns, product discovery | yangkat.id |
| qaryvia-forge | Creative production/product design | forge.parent-domain |
| qaryvia-ip | IP register, rights, licensing | ip.parent-domain |
| qaryvia-assets | Asset catalog/delivery | assets.parent-domain |
| qaryvia-marketplace | Storefront and later partner catalog | market.parent-domain |
| qaryvia-systems | Shared API/integration layer if justified | api.parent-domain |
| qaryvia-learning | Learner/family/teacher product | learn.parent-domain |
| qaryvia-institution | Institution workflow product | institutions.parent-domain |
| qaryvia-community | Moderated membership/community | community.parent-domain |

## Domain notes
yangkat.id is founder-proposed; ownership/availability is unverified. Confirm parent domain before final subdomains. Document DNS, TLS, redirects, auth boundaries, cookies, CORS and email DNS. Avoid broad shared cookies across subdomains unless security-reviewed.

## Repo standard
Every product repo should include README, statement, PRD, architecture, UX/flows, roadmap, security/privacy, provider decisions, setup/deploy, QA, changelog, rights/license notes and evidence/status log.

## Deployment
Use individual Pages/Workers or suitable providers per repo. No unnecessary CI/CD. Mark LIVE only after domain routing and production deployment are verified.
