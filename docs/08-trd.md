# Technical Requirements Document (TRD)

## 1. Platform
- Android 8+ for the hackathon. Code stays iOS-compatible.
- Node 22+ (26 is installed; if Expo tooling rejects it, use Node 22 LTS).
- TypeScript strict mode everywhere.

## 2. Free stack
| Need | Choice | Replaces (paid) | Free limit to watch |
|---|---|---|---|
| App | Expo + React Native + Expo Router | — | — |
| DB, auth, functions | Supabase Free | hosted backend | 500 MB DB, 500k function calls, pauses after 7 idle days |
| Login | Anonymous sign-in | SMS OTP | 30 per hour per IP |
| Vision and text AI | Gemini API free tier | paid vision APIs | low daily quota; data used by Google |
| AI fallback | Rule-based planner + manual entry | — | none |
| Family alerts | Telegram Bot API | Twilio SMS/WhatsApp | free |
| Manual share | `wa.me` link, SMS composer, phone call | — | carrier rates on SMS/call |
| Reminders | Expo local notifications | push service | on-device |
| Scheduler | `pg_cron` + `pg_net` | paid scheduler | — |
| PDF | `expo-print` + `expo-sharing` | PDF API | — |
| Prayer times | Aladhan API | — | cache daily |
| Charts | `react-native-svg` | chart SaaS | — |
| Build | Local Gradle build | store fees | needs Android Studio |
| CI, keep-alive | GitHub Actions | paid CI | free minutes |
| Tests | Jest | — | — |
| Design | Figma free (optional) | — | — |

Libraries: `zod` (validation), `i18next` + `react-i18next`, `zustand` (UI state),
`@react-native-async-storage/async-storage`, `expo-secure-store`.

## 3. Functional requirements
See [02](02-prd.md) and [04](04-user-stories.md).

## 4. Non-functional requirements
| Area | Requirement |
|---|---|
| Safety latency | Classification and safety screen < 300 ms, offline |
| Cold start | < 3 s on a mid-range phone |
| Offline | Log, safety, cached plan, rule-based plan, reminders |
| AI latency | Photo result < 8 s, then fall back to manual |
| Reliability | Writes are idempotent by client UUID |
| Security | RLS on every user table; no secrets in the app |
| Privacy | Photos never stored; no names sent to AI |
| Accessibility | See [06](06-ux-design-system.md) §9 |
| Localisation | `ur` and `en`, no hard-coded strings |
| Maintainability | Files ≤ 200 lines; rules 100% branch coverage |
| Size | Release APK under 60 MB target |

## 5. Constraints
- **Expo Go is not enough:** remote push is unavailable there on Android.
  We use local notifications only, and a development build for testing.
- Gemini free tier requires 18+ and must not receive personal information.
- Email on Supabase's default sender is limited to a few per hour, so login
  must not depend on email.

## 6. Configuration
| Variable | Where | Example |
|---|---|---|
| `EXPO_PUBLIC_SUPABASE_URL` | app `.env` | project URL |
| `EXPO_PUBLIC_SUPABASE_KEY` | app `.env` | publishable/anon key |
| `GEMINI_API_KEY` | function secret | never in app |
| `GEMINI_MODEL` | function secret | `gemini-4-hydrogen` (verify in console) |
| `TELEGRAM_BOT_TOKEN` | function secret | from BotFather |
| `TELEGRAM_WEBHOOK_SECRET` | function secret | random |
| `CRON_SECRET` | function secret + DB vault | random |
