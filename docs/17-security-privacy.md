# Security and Privacy

## 1. Data classes
| Data | Sensitivity |
|---|---|
| Readings, medicines, conditions | high |
| Family name, phone, chat id | high |
| Name, age, city | medium |
| Food list, rules | public |

Never collected: CNIC, payment data, location tracking, contacts list.

## 2. Threats and controls
| Threat | Control |
|---|---|
| User reads another user's data | RLS on every table; test it |
| Secret leaked from APK | only URL and publishable key in app |
| Stolen Telegram link | random 128-bit code, single use, 24 h, contact name shown to patient |
| Fake webhook or cron call | secret headers, constant-time compare |
| Spam of anonymous accounts or AI quota | per-user and per-IP limits |
| Malicious image or text to AI | schema-only output, known ids |
| Oversized upload | 1 MB cap, MIME check |
| Lost phone | session encrypted at rest; delete data from settings |
| Secret committed to git | `.env` ignored, GitHub secret scanning |
| Dependency risk | lockfile, `npm audit` before release |

## 3. Auth
- Anonymous sign-in creates a real user with a JWT.
- Session stored encrypted: AES key in SecureStore, data in AsyncStorage.
- Known limit: uninstalling loses the account. Later: link Google sign-in.

## 4. Function checklist
- [ ] Verify JWT and take user id from it, never from the body.
- [ ] Validate input with zod.
- [ ] Service role key used only server-side.
- [ ] No health values or names in logs.
- [ ] Generic error messages to clients.

## 5. Consent
Three separate consents, each versioned:
1. Store my health data (required).
2. Send photos or food text to an AI service that may use them to improve
   its products (optional; off means manual entry only).
3. Share alerts with a named family member (optional).
Language is plain Urdu or English. Each can be withdrawn.

## 6. Retention and rights
- Photos: processed in memory, never stored.
- Data kept until the user deletes it; "Delete my data" removes everything.
- Export: the PDF report plus a JSON export (later).
- Logs: platform defaults, no health content.

## 7. Legal posture
Pakistan's data-protection bill was not enacted as of the concept note; check
again before launch. Follow GDPR-style principles. Brand-neutral content only;
check DRAP promotion rules before any pharma sponsor.

## 8. Not a medical device
Show on onboarding, plans and reports: "Your doctor's advice comes first."
No diagnosis, no dose advice.

## 9. Incident plan
1. Revoke the leaked key. 2. Pause the affected function. 3. Review logs.
4. Tell affected users plainly. 5. Write the cause and the fix.

## 10. Before real patients
Clinician sign-off, paid or no-training AI terms, backups (free tier has
none), legal review, and a named person who handles deletion requests.
