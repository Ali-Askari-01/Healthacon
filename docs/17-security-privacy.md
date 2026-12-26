# Security and Privacy

## 1. Data classes
High: readings, medicines, conditions, family name/phone/chat id.
Medium: name, age, city. Public: food list, rules.
Never collected: CNIC, payments, location tracking, contacts list.

## 2. Threats and controls
| Threat | Control |
|---|---|
| Reading another user's data | user id only from verified JWT; scoped repositories; tests |
| Direct database access with public key | RLS on all tables, no policies |
| Secret in browser bundle | no secrets in `NEXT_PUBLIC_*`; check the build |
| Cross-site scripting | React escaping, no `dangerouslySetInnerHTML`, CSP |
| Clickjacking | `frame-ancestors 'none'` |
| Forged webhook or cron | secret header, constant-time compare |
| Stolen Telegram link | random 128-bit, single use, 24 h |
| Spam accounts, AI quota abuse | per-user and per-IP limits |
| Malicious upload | 1 MB cap, type and magic-byte check, never written to disk |
| Cached health data on shared computer | "Sign out and erase" clears IndexedDB and caches |
| Secret in git | `.env*` ignored, GitHub secret scanning |

## 3. Headers (set in `next.config`)
`Content-Security-Policy`, `Strict-Transport-Security`,
`X-Content-Type-Options: nosniff`, `Referrer-Policy: no-referrer`,
`Permissions-Policy` allowing only the camera on our origin.

## 4. Auth
Anonymous Supabase user; token in the browser's storage, so XSS protection
matters. Clearing browser data loses the account. Later: link Google sign-in.

## 5. API checklist
- [ ] Every route depends on `current_user` except health, webhook, jobs.
- [ ] Pydantic models reject unknown fields.
- [ ] No health values or names in logs.
- [ ] Generic messages for server errors.
- [ ] `/docs` disabled or protected in production.

## 6. Consent (versioned, withdrawable)
1. Store my health data (required).
2. Send photos or food text to an AI service that may use them to improve its
   products (optional; off means manual entry).
3. Share alerts with a named family member (optional).

## 7. Retention and rights
Photos processed in memory only. Data kept until deleted; "Delete my data"
removes the auth user and all rows.

## 8. Legal posture
Check Pakistan's data-protection law status before launch; follow GDPR-style
practice. Brand-neutral content; check DRAP rules before any pharma sponsor.

## 9. Not a medical device
"Your doctor's advice comes first." No diagnosis, no dose advice.

## 10. Before real patients
Clinician sign-off, no-training AI terms, backups, commercial hosting plan,
legal review, a named person for deletion requests.

## 11. If a key leaks
Revoke it, redeploy, review logs, tell affected users, record the fix.
