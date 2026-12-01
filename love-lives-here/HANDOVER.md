# Love Lives Here: developer handover

Start here. This file says what has been built, what was tested, and what is still left to do before launch.

## Where the code is
- Repository: `oneilthegeek/json-commander`, branch `claude/love-lives-here-ecommerce-7zfo89`
- The app is in the **`love-lives-here/`** folder. The rest of the repository is an unrelated VS Code extension (json-commander); don't touch it.
- To get it: `git clone -b claude/love-lives-here-ecommerce-7zfo89 https://github.com/oneilthegeek/json-commander && cd json-commander/love-lives-here`

## Stack
- Next.js 15 (App Router, standalone output) and React 19, in TypeScript
- PostgreSQL 16 with Drizzle ORM (migrations are in `drizzle/`)
- Paystack (initialise, verify and refund, plus signed webhooks)
- Vitest and Playwright for tests
- Docker and Caddy configs in `deploy/`

## Read in this order
1. `README.md`: features, local setup and environment variables. All variables are listed in `.env.example`.
2. `docs/DEPLOYMENT.md`: how to deploy to a server, plus Paystack webhook setup, backups and monitoring.
3. `INDEPENDENT_REVIEW.md`: the security and correctness review, what was fixed, and the known issues.
4. `docs/CHECKLIST.md`: the launch checklist.

## Tested (1 Dec 2026, latest commit)
- `npm test`: 70 of 70 passed (unit and integration tests, against a real Postgres).
- `npm run test:e2e`: 73 of 73 passed (Playwright against a production build). Covers checkout, the admin roles, refund races, stale-edit protection, authorisation, and slow-3G mobile pages.
- `npm audit --omit=dev`: 0 vulnerabilities.
- **Paystack was only tested against a local mock** (`tests/mocks/paystack-server.ts`). The owner has not shared keys, so no real Paystack call has been made.

## Must do before taking real orders
1. **Hosting.** The owner has only a domain and email on Hostinger, with **no web hosting plan**. The app needs Node.js and PostgreSQL, so a VPS with Docker or a managed Node and Postgres host will do. If you use Vercel, note the 4.5 MB request limit: customer photos (up to 6 MB) and voice notes (up to 12 MB) will fail unless uploads are moved to direct-to-storage.
2. **Domain.** The domain is **loveliveshereng.com**. When pointing it at the host, change **only the website A/AAAA/CNAME records**. Keep the Hostinger email **MX, SPF, DKIM and DMARC** records exactly as they are, or business email stops working.
3. **Secrets.** Put these in the host's secret settings, never in git:
   - `APP_SECRET`: 32 or more random bytes
   - `DATABASE_URL`
   - `PAYSTACK_SECRET_KEY`
   - the email provider keys
   - owner TOTP is enforced in production; leave `LLH_ALLOW_NO_MFA` and `LLH_E2E` **unset**
   - leave `SITE_PREVIEW_NOTICE` unset for the live site; set it on any staging site
4. **Paystack:**
   - First test with test keys: a card payment, a webhook to `/api/webhooks/paystack`, and a refund.
   - Then a real ₦100 payment and refund with live keys.
5. **Access control.** `src/app/admin/(app)/outbox/page.tsx` and the `outboxManual` action are gated by `orders.notes`, which the **writer** role also has, so writers can see customer emails and tracking links. Change both to `customers.pii` before creating any writer account. Today the owner is the only staff user.
6. **Business facts.**
   - The admin dashboard flags **13 prices still unverified** from the old site. The owner must confirm prices, delivery fees, contact details and policy text in the admin.
   - Nothing was invented. Where a fact was unknown, it is blank or flagged.
7. **Create the owner account** with `npx tsx scripts/create-staff.ts` (see README), then set up TOTP at first login.
8. **Product photos.**
   - The LLH Tag has no photo; it shows the illustration from the old site. Add a real photo in Admin, then Products.
   - Wide photos are shown whole (contain); tall ones fill the frame (cover).

## Previews already shared with the owner
- A look-only clickable copy (static, no backend): https://claude.ai/artifact/8rBRh28TWHy2rtXhWtM3fK
- The review report: https://claude.ai/artifact/G7usi6VSAnY2WZcKP96nxd
