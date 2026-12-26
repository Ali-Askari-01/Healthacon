# Phase 0 — Setup (Sat 26)

**Goal:** a monorepo and an empty app running on a real Android phone.
Read: [TRD](../docs/08-trd.md), [architecture](../docs/09-architecture.md),
[DevOps](../docs/19-devops-deployment.md).

## 0.1 Accounts and tools
- [ ] GitHub repo, Supabase project (Mumbai or Singapore region), Google AI
      Studio key, Telegram bot via BotFather.
- [ ] Android Studio with SDK; phone with USB debugging.

## 0.2 Repository
```powershell
git init
```
Root `package.json`:
```json
{ "name": "shakar-saathi", "private": true,
  "workspaces": ["apps/*", "packages/*"],
  "scripts": { "test": "jest", "typecheck": "tsc -b",
    "sync:core": "node scripts/sync-core.mjs",
    "check:lines": "node scripts/check-line-limit.mjs" } }
```
`.gitignore`: `node_modules`, `.env*`, `*.keystore`, `apps/mobile/android`,
`supabase/functions/_shared/core`.

## 0.3 Mobile app
```powershell
npx create-expo-app@latest apps/mobile
```
```powershell
cd apps/mobile; npx expo install expo-router expo-notifications expo-image-picker expo-image-manipulator expo-print expo-sharing expo-secure-store expo-speech expo-font expo-localization react-native-svg @react-native-async-storage/async-storage
```
```powershell
npm install @supabase/supabase-js zustand zod i18next react-i18next react-native-url-polyfill
```
Run it:
```powershell
npx expo run:android
```

## 0.4 Core package
`packages/core/{package.json,tsconfig.json,src/index.ts}` with strict mode,
`allowImportingTsExtensions`, `noEmit`. Add Jest with `ts-jest` or
`@swc/jest`.

## 0.5 Guard rails
- [ ] ESLint + Prettier with `max-lines: 200`.
- [ ] `scripts/check-line-limit.mjs` (see standards §9).
- [ ] `.github/workflows/ci.yml`: ci, typecheck, test, check:lines.

## 0.6 Early proofs (do these today, they are the risks)
- [ ] Release APK builds and installs (`gradlew assembleRelease`).
- [ ] RTL: force RTL on a test screen and restart the app.
- [ ] Ask organisers about criteria and submission format.

## Done when
- [ ] App shows "Shakar Saathi" on the phone.
- [ ] `npm test` and `npm run check:lines` pass.
- [ ] First commit pushed.
