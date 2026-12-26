# Shakar Saathi

Responsive web app (PWA) for Pakistani adults with type 2 diabetes.
Next.js (`web/`) · FastAPI (`api/`) · Supabase (`supabase/`).
Docs: `docs/README.md`. Plan: `plan/00-overview.md`.

## Non-negotiable
- No file over 200 lines.
- Zero cost. Never add a paid service, plan, domain or library.
- Rules decide, AI explains. AI output never changes a class or budget.
- Clinical numbers live only in `shared/rules.config.json` and are
  `PLACEHOLDER` until a clinician signs.
- Python is the authoritative rule engine; the TypeScript `classify` must pass
  `shared/rule-vectors.json`.
- The app never gives medicine or dose advice.
- Safety screens work offline.
- Browser uses Supabase for sign-in only; all data goes through FastAPI,
  scoped by the verified user id.
- No secrets in the browser or git. No names or ids sent to AI.
- All user text comes from message files (`ur`, `en`).
- Design mobile first.
