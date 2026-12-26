# Phase 8 — Release, Demo, Submit (Thu 31)

**Goal:** submit early, with backups.
Read: [DevOps](../docs/19-devops-deployment.md), [pitch](../docs/22-business-pitch.md),
[tests](../docs/18-test-plan.md).

## 8.1 Freeze (morning)
No new features. Fix S1 and S2 only.

## 8.2 Release build
- [ ] Keystore created and backed up outside git.
```powershell
cd apps/mobile/android; .\gradlew assembleRelease
```
- [ ] Install on a second phone from scratch.
- [ ] Open the APK as a zip and search for secret values: none present.

## 8.3 Backend check
- [ ] Migrations, functions, webhook, cron jobs.
- [ ] Gemini console: remaining quota.
- [ ] Keep-alive workflow runs once by hand.
- [ ] `npx supabase db dump` saved outside git.

## 8.4 Demo video
Follow the pitch doc script. Record phone screen with the built-in recorder
and a second camera for the family phone buzzing. Edit with a free editor.
Fictional data only.

## 8.5 Deck
Ten slides from the pitch outline. Free tool. Include one architecture
picture and one honest "what is not done yet".

## 8.6 Submission pack
- [ ] APK link  - [ ] video  - [ ] deck
- [ ] executive summary as PDF  - [ ] repo link (no secrets)
- [ ] test instructions for judges

## 8.7 Submit
Submit by mid-afternoon. Screenshot the confirmation.

## Done when
- [ ] Demo script passed twice on the release APK.
- [ ] Organiser confirmation received.
- [ ] Tag `v1.0-hackathon` pushed.

## Then
Follow "After submission" in [the overview](00-overview.md).
