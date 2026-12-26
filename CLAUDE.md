# Shakar Saathi

Diabetes companion app for Pakistani adults with type 2 diabetes.
Docs index: `docs/README.md`. Build plan: `plan/00-overview.md`.

## Non-negotiable
- No file over 200 lines.
- Free services only. Ask before adding anything with a price.
- Rules decide, AI explains. AI output never changes a class or budget.
- Clinical numbers live only in `packages/core/src/rules/rules.config.json`
  and are `PLACEHOLDER` until a clinician signs.
- The app never gives medicine or dose advice.
- Safety screens work offline.
- No secrets in the app or in git. No names or ids sent to AI.
- All user text goes through i18n (`ur`, `en`).

## Structure
`apps/mobile` (Expo) · `packages/core` (pure TS domain) · `supabase` ·
`docs` · `plan`.
