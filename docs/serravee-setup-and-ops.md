# SignuDoc Setup & Ops Guide

> **Hosting change (Dec 24, 2026):** At Phat's request, SignuDoc moved from the Tadpole Vercel team (`tadpole-industries`) to Phat's personal Vercel ("Phat's Personal Projects", `phatsteam`). The Neon database is unchanged. The old Tadpole project `signudoc` (`prj_R9ZwGtLJrWD4h5CxyufQMe1D3lZN`) and its empty Blob store `signudoc-documents` (`store_mnAn6s49NmdphdfM`) were deleted; the old URLs `signudoc-tadpole-industries.vercel.app` and `signudoc-five-beta.vercel.app` now return 404. Vercel Authentication (deployment protection) was turned off on the new project so signers can open signing links without a Vercel login.

This file is the home of Serravee's SignuDoc setup and operations notes; change it here by pull request. Company-level rules for sending agreements are in the company OS: [`os/signudoc.md` in `Serravee/serravee-skills`](https://github.com/Serravee/serravee-skills/blob/main/os/signudoc.md).

Serravee's self-hosted, open-source e-signature platform (replacing Dropbox Sign free-tier monthly limits), deployed as-is from `NYLLON-SOFTWARE/signudoc` (v0.10.0) on Phat's personal Vercel ("Phat's Personal Projects") + Serravee's Neon + Resend stack.

---

## 1. Live URLs & Immediate Next Step

- **Production URL:** https://signudoc-phatsteam.vercel.app
  - Secondary Vercel alias: https://signudoc-peach-one.vercel.app
- **First-Run Admin Setup:** https://signudoc-phatsteam.vercel.app/setup
  - **Status:** Setup is already complete. Phat's administrator account (`phat@serravee.com`, organization **Serravee**) was created on Dec 24, 2026, so `/setup` is closed and redirects to `/login`. Sign in at https://signudoc-phatsteam.vercel.app/login.
- **Public Verification Page:** https://signudoc-phatsteam.vercel.app/verify
- **API OpenAPI Spec:** https://signudoc-phatsteam.vercel.app/api/v1/openapi.json

### Optional Custom Domain (`sign.serravee.com`)
`serravee.com` DNS is managed externally on Namecheap (`dns1.registrar-servers.com` / `dns2.registrar-servers.com`), so the site is live on Vercel's production URL right now. To switch to `sign.serravee.com`:
1. In Namecheap DNS for `serravee.com`, add a **CNAME** record:
   - **Host:** `sign`
   - **Target:** `cname.vercel-dns.com`
2. In Vercel (`phatsteam` → `signudoc` → **Settings → Domains**), add `sign.serravee.com` and verify.

---

## 2. Infrastructure Inventory

| Component | Details |
| :--- | :--- |
| **GitHub Repo** | `https://github.com/Serravee/signudoc` (fork of `NYLLON-SOFTWARE/signudoc`, `main` branch) |
| **Vercel Team & Project** | Phat's personal Vercel: team "Phat's Personal Projects" (`phatsteam`, `team_q4ZY4114e4sLmHrBhwx70gKK`) → Project `signudoc` (`prj_8LaGAbQLFyhwlpGiqPLftPrlLTNP`), Git-linked to `Serravee/signudoc` `main` |
| **Production Deployment** | `dpl_FR1NQA2oyr1mwZXqddk1zmwNpPuo` (Next.js, Node 26, region `iad1`) |
| **Neon Postgres DB** | Org `Serravee` (`org-little-glade-55561449`) → Project `signudoc` (`shy-pond-83620268`, `aws-us-east-1`, Postgres 17) |
| **Vercel Blob Store** | `signudoc-documents` (`store_d9NsH3SJGJTJf9qu`, **private** access, `iad1`, on `phatsteam`) |
| **Email (Resend)** | `EMAIL_DRIVER=resend`, `EMAIL_FROM=sign@serravee.com`, `SUPPORT_EMAIL=help@serravee.com` (`serravee.com` verified in Resend `us-east-1`) |
| **Automated Crons** | Configured via `vercel.json`: daily backup (`0 8 * * *`), retention cleanup (`0 9 * * *`), webhook retries (`30 9 * * *`) |

### Configured Vercel Environment Variables (Production + Preview)
All secrets are stored as `sensitive` in Vercel (never committed to git):
- `DATABASE_URL` — Neon `signudoc` Postgres connection string
- `BLOB_READ_WRITE_TOKEN` — private `signudoc-documents` Vercel Blob store token
- `RESEND_API_KEY` — Serravee Resend API key (sourced from 1Password `serravee-team-env`)
- `EMAIL_DRIVER` = `resend`
- `EMAIL_FROM` = `sign@serravee.com`
- `SUPPORT_EMAIL` = `help@serravee.com`
- `BETTER_AUTH_SECRET` — 64-char random hex (keep stable: also encrypts the PDF seal key in Postgres). Regenerated on Dec 24, 2026 during the move to personal Vercel, while no seal key or envelope existed yet; do not rotate it from now on.
- `CRON_SECRET` — 64-char random hex protecting `/api/internal/*` cron routes
- `APP_URL` = `https://signudoc-phatsteam.vercel.app` (Production only) — the public production URL
- `BETTER_AUTH_URL` = `https://signudoc-phatsteam.vercel.app` (Production only) — Better Auth base URL, same as `APP_URL`

**Why `APP_URL` / `BETTER_AUTH_URL` are required here (fixed Dec 24, 2026):** With neither set, SignuDoc on Vercel production derives its URL from Vercel's `VERCEL_PROJECT_PRODUCTION_URL`, which is the project's own domain `signudoc-peach-one.vercel.app`, not the `signudoc-phatsteam.vercel.app` alias. Better Auth therefore rejected requests from `https://signudoc-phatsteam.vercel.app`: sign-in failed with `Invalid origin` and password reset failed with `Invalid redirectURL` (the "We couldn't send the reset link" error). Setting both variables to the public production URL makes that origin trusted; the `signudoc-peach-one` and `signudoc-git-main-phatsteam` URLs stay trusted through Vercel's system variables. They are set on Production only so preview deployments keep using their own preview URLs. If the production URL ever changes (for example to `sign.serravee.com`), update both variables and redeploy.

---

## 3. Admin & Team Sign-In

1. **Initial Setup (done):** Phat completed `/setup` with organization **Serravee** and administrator account `phat@serravee.com`. Sign-ups are limited to `@serravee.com` domains.
2. **Lock Down Account Creation:** Under **Settings → Organization / Access**, set who may create an account to **people at `@serravee.com`** (or invite-only) and optionally require 2FA for password sign-ins.
3. **Optional Branding:** Under **Settings → Branding**, upload Serravee's logo and brand color so signers see Serravee on signing pages and emails.
4. **Optional Google Workspace SSO:** To enable OIDC SSO later, register `<site-url>/api/auth/callback/sso` and set `SSO_ISSUER`, `SSO_CLIENT_ID`, `SSO_CLIENT_SECRET`, and `SSO_NAME` in Vercel env vars.
5. **External Signers:** Counterparties (advisors, clients, partners) never need a SignuDoc account; they sign directly from their unique email link.

---

## 4. Sending a Document with Signing Order (Counterparty First, Phat Countersigns Last)

1. Sign in to the dashboard and click **New envelope**.
2. Upload the finalized PDF (e.g., official FAST v3 Advisor Agreement).
3. Add recipients and enable **Signing order**:
   - **Order 1 (Counterparty):** Counterparty's full name and email address.
   - **Order 2 (Countersigner):** `Phat Le` — `phat@serravee.com`.
4. Place fields on the signature page (e.g., Page 3 on FAST v3):
   - Assign **Signature**, **Printed Name**, and **Date** fields to Signer 1.
   - Assign **Signature**, **Title**, and **Date** fields to Signer 2 (Phat).
5. Enter the envelope title and short cover message, then click **Send**.
6. **What happens next:**
   - SignuDoc emails Signer 1 from `sign@serravee.com`.
   - Only after Signer 1 completes signing does SignuDoc email Phat to countersign.
   - Once Phat countersigns, SignuDoc seals the final PDF + audit certificate and emails completed copies to both parties.

### Templates & API Automation
- **Templates:** Save recurring forms (like the FAST v3 Advisor Agreement) under **Templates** with roles (`Advisor`, `Founder`) and pre-placed signature fields.
- **API:** An administrator can generate an API key under **Settings → API keys** so Serravee apps or bots can create and send envelopes programmatically via `/api/v1/*`.

---

## 5. Verifying a Sealed PDF

1. Open https://signudoc-phatsteam.vercel.app/verify.
2. Drop any completed PDF onto the page.
3. The browser computes the file's cryptographic fingerprint locally (the PDF never leaves the device) and confirms whether it matches the exact sealed document SignuDoc produced.

---

## 6. Maintenance & Upgrades

- **Upgrading SignuDoc:** Sync `Serravee/signudoc` `main` with upstream `NYLLON-SOFTWARE/signudoc`. Vercel automatically runs `node db/migrate.mjs --optional && next build` on every deployment.
- **Critical Rule:** Never rotate `BETTER_AUTH_SECRET` without planning for the encrypted PDF seal key stored in Postgres (`seal_keys` table).
