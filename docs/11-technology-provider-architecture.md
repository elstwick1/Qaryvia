# Full-Stack & Provider Architecture

**Status: Proposed; final choices require requirements, pricing and privacy review.**

## Principles
Modular multi-repo; provider-neutral; free-first; minimize child data; adapters for auth, payment, AI, email, storage and analytics; export/migration and deletion paths; no unapproved paid billing or lock-in. Recheck current provider limits, terms, data region and pricing before adoption.

## Candidate stack
| Layer | Candidate | Purpose |
|---|---|---|
| Frontend/PWA | Cloudflare Pages | Public site and app deployment |
| Edge/API | Cloudflare Workers | APIs and business logic |
| Database | Cloudflare D1 | Early relational data |
| File storage | Cloudflare R2 | Product/media files with access control |
| Auth | Clerk, Firebase Auth, Supabase Auth | Compare guardian/teacher/institution roles, price and data policy |
| Alternative SQL | Supabase PostgreSQL | If query/reporting needs exceed D1 fit |
| Document/realtime DB | Firebase Firestore | Only when realtime/document model adds clear value |
| AI | BYOK provider API or Workers AI | Optional planning/content assistance with human review |
| Email | Resend or approved SMTP | Transactional messages; check quotas/deliverability |
| Analytics | Cloudflare Web Analytics or privacy-focused tool | Prefer aggregate metrics and minimization |
| Payment | Indonesian-capable gateway | Select after fees, refunds, recurring payments and legal terms reviewed |
| Search | Database search first | Dedicated search later if catalog grows |
| Speech/audio | Qualified ASR/speech provider | Later only after accuracy testing and expert validation |

## Provider decision record
Record feature, alternatives, free-tier/paid trigger, data sent, region, retention, terms/DPA, security, reliability, migration, owner, approval and review date.

## Data domains
Product catalog/IP/license metadata; adult accounts and guardian consent; child learning records only if necessary and approved; institution/teacher roles; transactions/support; minimized analytics.

## Deployment
Separate preview/staging/production. Production data changes require backup and approval. Secrets stay in secret managers. No CI/CD unless approved. Verify deploy/domain before LIVE status.

## ADRs needed
Framework, DB, auth, payment, AI, storage, analytics, domain/cookie model, child-data handling and institution tenancy.
