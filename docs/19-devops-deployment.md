# DevOps and Deployment

## 1. Accounts (all free)
GitHub · Supabase · Google AI Studio · Telegram (BotFather).

## 2. Local tools
Node, Git, Android Studio (SDK + emulator), Supabase CLI via `npx`.
Docker is only needed for a local Supabase; we develop against the free cloud
project to save setup.

## 3. Environments
| Name | Use |
|---|---|
| dev | the single free project during the build |
| demo | second free project with fictional data (optional) |

## 4. Git
`main` is always runnable. Short branches `feat/…`, `fix/…`. Small commits
in the form `type: summary`.

## 5. Database
```
npx supabase link --project-ref <ref>
npx supabase db push
```
Never edit the schema in the dashboard without adding a migration.

## 6. Functions
```
npm run sync:core
npx supabase secrets set --env-file supabase/.env
npx supabase functions deploy
```

## 7. Telegram webhook
Set once with the bot API `setWebhook`, passing the function URL and
`secret_token`.

## 8. App builds
```
npx expo run:android
npx expo prebuild --platform android
cd apps/mobile/android
.\gradlew assembleRelease
```
APK: `android/app/build/outputs/apk/release/`. Create a signing keystore with
`keytool`, keep it outside git, and back it up. Fallback: EAS free builds
(limited per month).

## 9. Distribution
Attach the APK to a GitHub Release or send it directly. Test install on a
second phone.

## 10. Keep the free project awake
`.github/workflows/keepalive.yml`, twice a week: a simple authenticated REST
query against `food_items`. Check the dashboard the day before the finale.

## 11. CI
On each push: `npm ci`, typecheck, lint, test, and the 200-line check:
```
node scripts/check-line-limit.mjs
```

## 12. Backups
The free plan has none. Before the finale: `npx supabase db dump` and keep
seed data in git.

## 13. Demo-day backup
Recorded video, second phone with the APK, rule-based mode (no AI), and
mobile data as well as venue Wi-Fi.

## 14. Release checklist
- [ ] Tests pass  - [ ] Secrets absent from APK  - [ ] Migrations applied
- [ ] Functions deployed  - [ ] Webhook set  - [ ] Cron jobs listed
- [ ] AI quota checked  - [ ] Version and rule version shown in settings
