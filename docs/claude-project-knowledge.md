# ICA CRM (icacrmweb): Project Knowledge

Last updated: 2026-10-19. This file mirrors Claude Code's workspace memory on the VPS. It contains no secrets.

## Product
- ICA CRM is a multi-tenant SaaS CRM for agencies, live at https://crm.icaweb.in. The marketing site is https://icaweb.in, and pricing is at icaweb.in/#pricing.
- Owner/operator: Sameer, ICA (Innovation, Consulting & Automation). GitHub repo: icassameer/icacrmweb.in, branch `master`.

## Stack
- Frontend: React 18, Vite 7, wouter, TanStack Query (`client/src`).
- Backend: Express 5. The main API file is `server/routes.ts`, and the cron lives in `server/index.ts`.
- Data: Drizzle ORM on PostgreSQL 16, database `ica_crm`. The schema is in `shared/schema.ts`.
- Integrations: Razorpay (subscriptions and add-on payments via webhooks), OpenAI, Sarvam, Anthropic, Resend email, and an external RC vehicle-registration lookup API.

## Domain model
- **Tenancy:** everything is keyed by `agency_code`, which looks like `ICA-XXXXXX` and contains a hyphen. Users link to agencies by `agency_code`; there is no `agency_id`.
- **Roles:** MASTER_ADMIN (platform owner), AGENCY_ADMIN, TEAM_LEADER, TELE_CALLER.
- **Plans:** BASIC, PRO and ENTERPRISE. RC lookups are limited to 0, 50 and 200 per month respectively.
- **Subscription status:** TRIAL, ACTIVE, EXPIRED or SUSPENDED. It is stored on the agency in `subscription_status`, `subscription_expiry` and `is_active`.
- **Lead statuses:** NEW, CONTACTED, FOLLOW_UP, CONVERTED, NOT_INTERESTED, RENEWAL. A lead moves from CONVERTED to RENEWAL automatically after 10 months.
- **Modules:** leads, users and approvals, dashboard, attendance, meetings, commissions, payments, reports, services, RC lookup and records, upgrade requests, add-on credits, audit logs, notifications, subscription.
- **Auth:** a 24-hour JWT plus a per-user session token, so each user has one active session. Endpoints are guarded by role and by plan.

## Hosting and deploy
- One VPS at 203.174.22.119, app folder `/var/www/ica-crm`. nginx handles TLS and proxies to PM2 process `ica-crm` on port 5000.
- The same server also runs `aplm-crm` (port 5001), `ica-pulse-api` (FastAPI) and PostgreSQL.
- To deploy, run `./deploy.sh` on the server. It pulls `master`, builds, restarts and health-checks the app, and rolls back automatically if anything fails. Use `./deploy.sh --no-pull` to deploy local changes that aren't pushed yet.
- GitHub access from the server uses SSH deploy keys, one per repo. No tokens are stored on the server.
- SSL: Cloudflare sits in front and renews its own certificate. The server's certificates are renewed automatically by certbot, which runs twice a day.

## Operations log
| Date | Event |
|---|---|
| 2027-01-01 | README and SOP updated to v9.9.0 (Calendar, converted-lead lock, user-delete check, APLM sync and deploy steps). The README now lists env variable names only. |
| 2027-01-01 | ICA and APLM: only the Agency Admin can delete converted leads (other leads: Team Leaders only). Deleting a user is refused while leads are assigned to them, and never deletes leads. Master Admin has a Calendar: agency subscription end dates, agency events, RC insurance expiries, holidays, and private events stored under agency code `PLATFORM`; no lead data. APLM has no Master Admin user yet. APLM's plan page and email now show its real RC limits (1,200/year ENTERPRISE, 600/year PRO). |
| 2027-01-01 | Converted leads are locked on ICA and APLM: only the Agency Admin can change their status (server check in `PATCH /api/leads/:id`, disabled Status box in the form). The 10-month move to RENEWAL still runs and unlocks the lead. |
| 2027-01-01 | Calendar opened to Tele Callers on ICA and APLM. Admin and Team Leaders see all insurance expiries with contact numbers (Team Leaders assign leads, so the owner wants them to see everything). Tele Callers see only vehicles of leads assigned to them. Follow-ups: Admin all, Team Leader own team, Tele Caller own. |
| 2027-01-01 | Added the Calendar tab (month view and list: agency events, lead follow-ups, RC insurance expiries, fixed holidays). RC Lookup is now a tab inside it. New table `calendar_events`, created with `script/sql/2027-01-calendar-events.sql`. Surepass returns no mobile numbers, so insurance expiries show the phone of the lead whose remarks contain `RC: <number>`. Deployed to ICA, then ported and deployed to APLM (`78060ad`). |
| 2026-10-19 | Rewrote `deploy.sh` (safe one-command deploy with rollback). Bot requests (malformed URLs, bad JSON, foreign origins) now get 400/403 and no longer fill the error log. Confirmed SSL auto-renewal works. |
| 2026-10-19 | Fixed `/api/addons/balance`. Its validation rejected hyphenated agency codes, so the add-on balance never loaded. It now accepts them, requires login, and only returns the user's own agency. Deployed, committed and pushed. |
| 2026-10-19 | Server now pushes to GitHub with an SSH deploy key. The plain-text token was removed from the git config, and the 11 unpushed commits are now on GitHub. |
| 2026-10-19 | Deployed the Subscription Expired screen change: the Agency Code box always shows, with "N/A" when there is no code. |
| 2026-10-19 | Extended the subscription for agency ICA-N9ZYQZ (admin user Sam) by 365 days. Status is ACTIVE until 2027-10-19 and an audit log entry was written. It had been expired since 2026-07-27. |
| 2026-10-19 | Health check: site, APIs, database and cron all OK. This is the only agency in the database, and the last lead activity was on 2026-05-21. |

## Business context
- Target market: Indian insurance agencies. Planned pricing range is ₹2,500–₹12,000.
- APLM CRM is a white-label fork for client APLM (Ashutosh Sales and Marketing Pvt. Ltd.) with its own branding and an RC limit of 1,200/year on ENTERPRISE (600/year on PRO).
- Sales process: telecallers only book demos. Sam runs demos and closes deals. The Sales Executive never offers discounts on their own.
- RC lookup provider: Surepass (rc-full endpoint).
- Azure migration is deferred until there are about 10+ agency clients or enterprise uptime needs.

## Roadmap (pending)
- WhatsApp integration via WhatsAssure BSP: `agency_whatsapp_settings` and `whatsapp_messages` tables, plus a `server/whatsapp.ts` service. Not started.
- Sarvam Batch API for audio over 30 seconds, with built-in diarization.
- icaweb.in multi-page redesign (/about, /features, /pricing, /contact), staged in icaweb-in-v2.
- /insurance-crm SEO landing page with SoftwareApplication JSON-LD.
- aplmsales.com full website. Resend domain verification for aplmsales.com. ImprovMX for support@icaweb.in.
- VPS DNS fix (1.1.1.1 / 8.8.8.8 plus IPv4 precedence). SSH key login for VS Code Remote SSH.

## Open follow-ups
- [x] Revoked the old GitHub personal access token. Both repos on the server (icacrmweb.in, aplm) now use their own SSH deploy keys. Done 2026-10-19.
- [x] Quieted bot noise in the error log. Done 2026-10-19.
- [x] Fixed `deploy.sh`. Done 2026-10-19.
- [x] Confirmed SSL auto-renewal. Done 2026-10-19.
- [ ] Optional: split the 1 MB frontend bundle (code-splitting) for faster first load.
- [ ] Find the cause of the one-off `POST /api/meetings` 500 error, if it happens again.
