# ICA CRM — Enterprise Lead Management System
> Innovation, Consulting & Automation | Support: +91 99679 69850 | support@icaweb.in

---

## 📋 PROJECT BLUEPRINT
*This is the single source of truth. Share this file at the start of any new session to resume work instantly.*

---

## 🔗 Quick Reference

| Item | Detail |
|------|--------|
| **Live URL** | https://crm.icaweb.in |
| **Marketing Site** | https://icaweb.in |
| **GitHub** | https://github.com/icassameer/icacrmweb.in |
| **Branch** | `master` |
| **Server IP** | 203.174.22.119 |
| **Server Name** | crmicawebin (HostBet) |
| **SSH** | `ssh -p 2222 root@203.174.22.119` |
| **Passwords** | Never stored in this file. Ask Sameer. |
| **Working Dir** | /var/www/ica-crm |
| **Website Dir** | /var/www/icaweb-in |
| **OS** | Ubuntu 24.04 LTS |
| **Plan** | Micro — 2 vCPU, 4GB RAM, 40GB NVMe + 1GB Swap |
| **Support Portal** | https://clients.hostbet.in/ |
| **Current Version** | v9.9.0 |

---

## 🗄️ Database

| Item | Detail |
|------|--------|
| **Engine** | PostgreSQL 16 |
| **Database** | ica_crm |
| **User** | postgres |
| **Password / URL** | In `DATABASE_URL` in the server `.env` only |
| **ORM** | Drizzle ORM |

---

## ⚙️ Server .env

Values live only in `/var/www/ica-crm/.env` on the server. Never commit them.

| Variable | Used for |
|----------|----------|
| `SESSION_SECRET` | Signing logins |
| `DATABASE_URL` | PostgreSQL connection |
| `CROSS_DB_URL` | Shared RC cache with APLM |
| `NODE_ENV`, `ALLOWED_ORIGINS` | App mode and allowed sites |
| `OPENAI_API_KEY`, `ANTHROPIC_API_KEY`, `SARVAM_API_KEY` | AI features |
| `RESEND_API_KEY`, `FROM_EMAIL`, `FROM_NAME` | Email |
| `RC_API_KEY`, `RC_API_URL` | RC Lookup (Surepass) |
| `RAZORPAY_KEY_ID`, `RAZORPAY_KEY_SECRET`, `ADDON_WEBHOOK_SECRET` | Payments |

---

## 🏗️ Tech Stack

| Layer | Technology |
|-------|-----------|
| Frontend | React 18 + Vite + TailwindCSS + Shadcn UI |
| Backend | Express.js 5 + TypeScript |
| Database | PostgreSQL 16 + Drizzle ORM |
| AI Transcription | OpenAI Whisper + GPT-4o (AI Proceeding) |
| AI Suite | Anthropic Claude — Haiku (scoring/remarks) + Sonnet (chatbot) |
| Email | Resend API — domain icaweb.in (Verified) |
| Payments | Razorpay (live) — UPI, Cards, NetBanking, Wallets, EMI |
| RC Lookup | Surepass API (LIVE — production key active) |
| Process Manager | PM2 fork mode (1 instance per app) |
| Web Server | Nginx + SSL (Let's Encrypt — auto-renew cron active) |
| Security | Fail2Ban + UFW + Nginx rate limiting + Zod + Single Session |

---

## 👥 Roles & Access

| Role | Access |
|------|--------|
| MASTER_ADMIN | Full system — all agencies, users, plans, upgrade approvals, subscription management, payment history, activate subscriptions, send prospect emails, platform Calendar (subscription end dates, RC expiries, private events; no customer leads) |
| AGENCY_ADMIN | Own agency — leads (all), users, AI Proceeding, RC lookup, reports, plan upgrades, AI Tools (PRO+), addon credits, office location, commission settings, attendance, assign TL to telecallers, Calendar (everything in the agency). Only role that can change the status of a converted lead or delete it |
| TEAM_LEADER | Own team only — leads (their team), their telecallers, team performance, team attendance, team commission grouped view, assign leads, edit lead name/phone. In Calendar and RC Lookup: all vehicles of the agency |
| TELE_CALLER | Own assigned leads (default: NEW filter) — update status/remarks, Polish with AI, WhatsApp, punch in/out attendance, own commissions, Calendar (own leads only) |

> TEAM_LEADER is the **only** role that can assign leads to telecallers.
> Each telecaller belongs to exactly **one** Team Leader — set by Agency Admin via pencil icon.
> **Single session enforcement** — new login invalidates all previous sessions.

---

## 💰 Pricing Plans (FINAL — LOCKED)

| Feature | BASIC Rs 2,500/mo | PRO Rs 5,500/mo | ENTERPRISE Rs 12,000/mo |
|---------|:-:|:-:|:-:|
| Leads | Custom | Custom | Custom |
| Users | Custom | Custom | Custom |
| AI Proceeding | No | 15/month | 40/month |
| RC Lookup | No | 50/month | 200/month |
| AI Tools | No | Yes | Yes |
| AI Chatbot | No | No | Yes |
| Attendance & Commission | Yes | Yes | Yes |
| WhatsApp | Yes | Yes | Yes |
| Subscription | 30 days | 30 days | 30 days |

---

## 📅 Calendar

Month view plus a list. RC Lookup is a tab inside it for Agency Admin and Team Leader.

| Shown | Master Admin | Agency Admin | Team Leader | Telecaller |
|-------|:-:|:-:|:-:|:-:|
| Agency events | All, view only | All | All | All |
| Lead follow-ups | No | All | Own team | Own leads |
| Insurance expiries (RC) | All agencies, no lead phone | All | All | Vehicles of own leads |
| Agency subscription end dates | Yes | No | No | No |
| Fixed holidays | Yes | Yes | Yes | Yes |
| Edit or delete events | Own (private) | Any in agency | Own | Own |

- Surepass returns no mobile numbers. The contact number comes from the lead whose remarks contain `RC: <number>`, which "Add as Lead" writes. Do not remove that text. Without a matching lead it says "Not available".
- Insurance expiries need the PRO or ENTERPRISE plan.
- Festivals that move each year (Diwali, Eid) are added as events.

---

## 🔒 Converted Leads & User Deletion

- A lead can be marked CONVERTED only when a service is selected.
- Once CONVERTED, only the Agency Admin can change the status or delete the lead. Others can still edit remarks and Team Leaders can reassign it.
- Changing the status away from CONVERTED deletes that lead's commission record.
- After 10 months a converted lead moves to RENEWAL automatically and is unlocked.
- A user who still has assigned leads cannot be deleted. Reassign the leads first, or deactivate the user.

---

## ✅ RC Lookup — LIVE

RC Lookup is fully live using Surepass production API.

| Item | Detail |
|------|--------|
| **API Provider** | Surepass Technologies Pvt. Ltd. |
| **Production URL** | https://kyc-api.surepass.io/api/v1/rc/rc-full |
| **Account** | ica.ssameer_152413@surepass.io |
| **Key expiry** | 2026-05-02 (sandbox token in console) |
| **Data stored** | vehicle_details, owner_details, insurance_details, tax_details, pucc_details |
| **Sort order** | Expired first (most recent at top), then soonest to expire |
| **Cache** | 7-day cache, shared between ICA and APLM — same RC number won't call the API again within 7 days |
| **Limits** | ICA: PRO 50/month, ENTERPRISE 200/month. APLM: PRO 600/year, ENTERPRISE 1,200/year |

### Adding RC Key to new environment
```bash
echo 'RC_API_KEY=<key>' >> /var/www/<app>/.env
echo 'RC_API_URL=https://kyc-api.surepass.io/api/v1/rc/rc-full' >> /var/www/<app>/.env
pm2 restart <app> --update-env
```

---

## Performance Scoring Formula

| Metric | Weight | Description |
|--------|--------|-------------|
| Conversion Quality | 50% | PRIMARY — 0 conversions never ranks above any conversion |
| Follow-Up Discipline | 20% | % of follow-ups NOT overdue |
| Speed to Contact | 15% | Avg hours to first contact |
| Lead Coverage | 10% | % of leads moved from NEW |
| Closure Decisiveness | 5% | % marked NOT_INTERESTED |

Confidence threshold: 20 leads. Neutral baseline: 25.

---

## Agency Onboarding Flow

```
Step 1  — MASTER_ADMIN creates agency + admin (welcome email auto-sent)
Step 2  — Activate subscription
Step 3  — Agency Admin logs in, changes password, sets office GPS
Step 4  — Set commission per service (Services page)
Step 5  — Set default commission (Commission page)
Step 6  — Create Team Leaders
Step 7  — Create Telecallers, assign each to a Team Leader (pencil icon)
Step 8  — Team Leader uploads leads, assigns to telecallers
Step 9  — Telecallers punch in, call leads, update status
Step 10 — On CONVERTED, commission auto-created
Step 11 — Agency Admin marks commission as PAID
Step 12 — Renewal: pay on icaweb.in with agency code, auto-activates
```

---

## APLM White-Label CRM

| Item | Detail |
|------|--------|
| **CRM URL** | https://crm.aplmsales.com LIVE |
| **GitHub** | https://github.com/icassameer/aplm |
| **Working Dir** | /var/www/aplm-crm |
| **PM2** | `aplm-crm`, port 5001, fork mode |
| **Database** | aplm_crm (separate) |
| **Agency Admin** | Ram_mane (Parshuram Mane) — APLM-001 — ENTERPRISE |
| **Team Leaders** | Rekha Ramesh Rudroj, P Mane (Pmane@aplmsales.com) |
| **Current Version** | Same features as ICA v9.9.0 |
| **RC limit** | 1,200/year on ENTERPRISE (600/year on PRO) |
| **Master Admin** | None |
| **WhatsApp** | APLM Team — +91 8830242124 |

### Syncing ICA to APLM

Test on ICA first. Then move only the changed lines, never whole files:

```bash
git -C /var/www/ica-crm diff <old-commit> <new-commit> > /tmp/sync.patch
cd /var/www/aplm-crm && git apply --check /tmp/sync.patch   # must pass before you go on
git apply /tmp/sync.patch && git diff                       # review every line
```

**Never copy** `login.tsx`, `app-sidebar.tsx` (APLM branding) or `server/routes.ts` (APLM's own RC limits).
**Do not use** `npm run db:push`. Run the matching file in `script/sql/` instead.

---

## Key Fixes & Patterns (v9.8.x)

| Fix | Detail |
|-----|--------|
| Search focus | useRef + placeholderData on leads query — prevents input losing focus |
| Follow-up date | toLocaleDateString('en-GB', {day:'numeric', month:'short', year:'numeric'}) |
| Dashboard charts | CONTACTED status excluded — 4 statuses: New, Follow Up, Converted, Not Interested |
| RC Lookup fetch | Uses raw fetch() with Bearer token — NOT apiFetch (which unwraps data.data) |
| RC data transform | Surepass raw → nested vehicle_details/owner_details/insurance_details |
| Eye toggle | All password fields — change-password.tsx and users.tsx reset dialog |
| Commission backfill | SQL: INSERT commissions JOIN services ON name+agency_code for missing CONVERTED leads |

---

## Security Configuration

| Protection | Status | Detail |
|-----------|--------|--------|
| SSL/HTTPS | Active | Auto-renew cron monthly |
| Single Session | Active | sessionToken in DB |
| Port 5000/5001/8080 | Blocked | UFW deny |
| .env / .git | Blocked | Nginx 404 |
| Login rate limit | Active | 5/min |
| API rate limit | Active | 30/min |
| Fail2Ban SSH | Active | maxretry=3, ban=24h |
| Fail2Ban Nginx | Active | maxretry=10, ban=1h |
| Swap | 1GB | OOM protection |

---

## Common Server Commands

```bash
ssh -p 2222 root@203.174.22.119
cd /var/www/ica-crm
pm2 status
pm2 logs ica-crm --lines 50 --nostream

# Deploy ICA CRM (builds, restarts, health-checks, rolls back on failure)
cd /var/www/ica-crm && ./deploy.sh

# Deploy APLM CRM (no deploy.sh: back up the build first)
cd /var/www/aplm-crm && cp -a dist /var/backups/aplm-crm-dist-$(date +%F-%H%M)
npm run build && pm2 restart aplm-crm && pm2 logs aplm-crm --lines 20 --nostream

# DB checks
psql -U postgres -h localhost -d ica_crm -c "SELECT name, agency_code, plan, subscription_status FROM agencies;"
psql -U postgres -h localhost -d aplm_crm -c "SELECT name, agency_code, plan, subscription_status FROM agencies;"

# Fix TL leads after assignment (one-time)
psql -U postgres -h localhost -d ica_crm -c "UPDATE leads SET team_leader_id = users.team_leader_id FROM users WHERE leads.assigned_to = users.id AND users.team_leader_id IS NOT NULL;"

# Backfill missing commissions
psql -U postgres -h localhost -d aplm_crm -c "INSERT INTO commissions (agency_code, user_id, lead_id, amount, paid_status) SELECT l.agency_code, l.assigned_to, l.id, s.commission_amount, 'PENDING' FROM leads l JOIN services s ON s.name = l.service AND s.agency_code = l.agency_code WHERE l.status = 'CONVERTED' AND l.id NOT IN (SELECT lead_id FROM commissions WHERE agency_code = 'APLM-001') AND l.service IS NOT NULL;"

# Git tags
git tag -a vX.X.X -m "Description" && git push origin vX.X.X
```

---

## Key File Locations

| File | Path |
|------|------|
| Backend entry + cron | server/index.ts |
| Backend routes | server/routes.ts |
| Storage layer | server/storage.ts |
| DB schema | shared/schema.ts |
| Email templates | server/email.ts |
| Login page | client/src/pages/login.tsx |
| Leads page | client/src/pages/leads.tsx |
| Dashboard | client/src/pages/dashboard.tsx |
| Calendar | client/src/pages/calendar.tsx |
| Database scripts | script/sql/ |
| RC Lookup | client/src/pages/rc-lookup.tsx |
| Attendance page | client/src/pages/attendance.tsx |
| Commission page | client/src/pages/commission.tsx |
| Change Password | client/src/pages/change-password.tsx |
| Services page | client/src/pages/services.tsx |
| Users page | client/src/pages/users.tsx |
| Reports page | client/src/pages/reports.tsx |
| Nginx (CRM) | /etc/nginx/sites-enabled/ica-crm |
| Nginx (APLM) | /etc/nginx/sites-enabled/aplm-crm |
| Marketing website | /var/www/icaweb-in/index.html |
| Fail2Ban config | /etc/fail2ban/jail.d/custom.conf |

---

## Troubleshooting

| Problem | Solution |
|---------|---------|
| Site not loading | pm2 restart ica-crm --update-env |
| 502 Bad Gateway | curl http://localhost:5000/api/auth/me — rebuild if fails |
| TL sees no leads | UPDATE leads SET team_leader_id = users.team_leader_id FROM users WHERE leads.assigned_to = users.id AND users.team_leader_id IS NOT NULL |
| RC Lookup not working | Check RC_API_KEY + RC_API_URL in .env then pm2 restart ica-crm --update-env |
| RC shows old data | 7-day cache — delete from rc_records table to force fresh lookup |
| Calendar says "Contact: Not available" | No lead has `RC: <number>` in its remarks. Agency Admin: RC Lookup, then Add as Lead |
| Status box is greyed out | The lead is converted. Only the Agency Admin can change it |
| Cannot delete a user | They still have leads. Reassign them, or deactivate the user |
| Session expired | Normal — user logged in elsewhere. Re-login required. |
| Punch-in blocked | Check office location set by Agency Admin |
| Commission not created | Check lead has assignedTo + CONVERTED status + service assigned |
| Browser showing old UI | Hard refresh Ctrl+Shift+R or Incognito |
| SSL expired | certbot renew && systemctl reload nginx |
| Build fails | rm -rf dist && npm run build |

---

## Git Tags

| Tag | Date | Description |
|-----|------|-------------|
| `v9.9.0` | Jan 1, 2027 | Calendar for all roles, contact numbers from leads, converted-lead lock, user-delete check |
| (untagged) | Apr–Oct 2026 | RENEWAL status, login block on expired subscription, AI Proceeding fixes, month-wise RC history, safe deploy.sh |
| `v9.8.11` | Apr 8, 2026 | CONVERTED needs a service |
| `v9.8.8`–`v9.8.10` | Apr 7, 2026 | 7-day RC cache shared with APLM |
| `v9.8.6`–`v9.8.7` | Apr 6, 2026 | RC Lookup: Add as Lead and WhatsApp button |
| `v9.8.5` | Apr 6, 2026 | RC Lookup LIVE — Surepass production API, persistence fix |
| `v9.8.4` | Apr 6, 2026 | Dashboard chart fix — remove CONTACTED/In Progress, 4 clean statuses |
| `v9.8.3` | Apr 6, 2026 | RC lookup response transform, sort by insurance expiry |
| `v9.8.2` | Apr 6, 2026 | Eye toggle on reset/change password, APLM WhatsApp branding |
| `v9.8.1` | Apr 3, 2026 | Search focus fix, follow-up date format, APLM favicon+title |
| `v9.8` | Apr 2, 2026 | Attendance redesign, feature showcase on icaweb.in, demo agency seeded |
| `v9.7` | Apr 1, 2026 | teamLeaderId schema, TL team isolation, edit TL UI, scoring fix |
| `v9.6` | Apr 1, 2026 | Lead report TL+TC columns, single session, security hardening |
| `v9.5` | Apr 1, 2026 | Circuit pulse, commission summary, renewal card, secure payment |
| `v9.4` | Mar 30, 2026 | GPS attendance, commission system, Polish with AI |
| `v9.3` | Mar 28, 2026 | Mobile responsive, PM2 fork, APLM white-label |
| `v9.2` | Mar 25, 2026 | AI Suggest, Bulk WhatsApp, In Progress stat |
| `v9.1` | Mar 21, 2026 | Agency Business Profile |
| `v8.0` | Mar 18, 2026 | AI Suite, Payment History |
| `v7.0` | Mar 18, 2026 | Daily subscription cron |
| `v6.0` | Mar 17, 2026 | Subscription system, Razorpay webhook |

---

## Pending Tasks

| Task | Priority |
|------|----------|
| Build aplmsales.com marketing website | HIGH |
| Verify aplmsales.com domain in Resend | MEDIUM |
| Auto-reply support@icaweb.in (ImprovMX) | MEDIUM |
| Sarvam Batch API upgrade (60-min files + diarization) | LOW |

---

## Demo Logins

Not stored here. Ask Sameer.

---

*Last updated: January 1, 2027 | v9.9.0 | Sameer Bagwan | ICA — Innovation, Consulting & Automation*
