# Phase 0 — Setup (Sat 26)

**Goal:** an empty web app and API, both live on the internet for free.
Read: [TRD](../docs/08-trd.md), [architecture](../docs/09-architecture.md),
[DevOps](../docs/19-devops-deployment.md).

## 0.1 Accounts (no cards)
- [ ] Vercel, Supabase (Mumbai or Singapore), AI Studio key, Telegram bot.
- [ ] Invite teammates to GitHub.

## 0.2 Web
```powershell
npx create-next-app@latest web --typescript --tailwind --app --src-dir --eslint
```
```powershell
cd web; npm install @supabase/supabase-js next-intl zustand idb-keyval recharts
```
```powershell
cd web; npm install -D vitest prettier
```
Add the `/api/:path*` rewrite to `next.config.ts`.

## 0.3 API
```
api/requirements.txt       fastapi pydantic-settings supabase httpx
                           pyjwt[crypto] pywebpush fpdf2 python-multipart
api/requirements-dev.txt   -r requirements.txt, uvicorn pytest ruff mypy
api/app/main.py            create_app(), include routers
api/app/core/config.py     Settings (pydantic-settings)
api/app/core/errors.py     typed errors + handler
api/app/routers/health.py  GET /api/v1/health
```

## 0.4 Shared and guard rails
- [ ] `shared/rules.config.json`, `rule-vectors.json`, `foods.json`.
- [ ] `scripts/sync_shared.py` (`--check` mode), `scripts/check_line_limit.py`.
- [ ] `.gitignore`: `node_modules`, `.next`, `.venv`, `.env*`, `__pycache__`.
- [ ] `.github/workflows/ci.yml`.

## 0.5 Deploy today (the biggest risks)
- [ ] Two Vercel projects with root `web` and `api`.
- [ ] `https://<web>/api/v1/health` returns OK through the rewrite.
- [ ] A test page in Urdu with `dir="rtl"` looks right on a phone.
- [ ] A teammate's push still deploys.
- [ ] Ask organisers: is a web app accepted? Criteria? Format?

## Done when
- [ ] Both live, CI green, first commit on `main`.
