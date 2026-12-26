# DevOps and Deployment (zero cost)

## 1. Free accounts
GitHub · Vercel (Hobby) · Supabase · Google AI Studio · Telegram BotFather.
If any asks for a card, stop and pick the free path.

## 2. Local tools
Node 22 or 24 LTS, Python 3.12+, Git. No Android Studio needed.

## 3. Run locally
Web:
```
cd web
npm install
npm run dev
```
API:
```
cd api
python -m venv .venv
.venv\Scripts\activate
pip install -r requirements-dev.txt
uvicorn app.main:app --reload --port 8000
```
`web/next.config.ts` rewrites `/api/:path*` to `API_URL`
(local: `http://localhost:8000`).

## 4. Database
```
npx supabase link --project-ref <ref>
npx supabase db push
```

## 5. Vercel: two projects, one repo
| Project | Root directory |
|---|---|
| `shakar-saathi` | `web` |
| `shakar-saathi-api` | `api` |

Add environment variables in each project. Pushes to `main` deploy.
Hobby teams have limits on who can deploy from a private repo: keep the Vercel
account and repo under one person, and check a teammate's push deploys.
**Day 1:** confirm Vercel detects `app/main.py`; if not, add `api/index.py`
with `from app.main import app`. Turn off Vercel deployment protection for the
API, or the rewrite and webhook get blocked.

## 6. One-time setup
- VAPID keys: `npx web-push generate-vapid-keys`.
- Telegram `setWebhook` to `https://<api>/api/v1/telegram/webhook` with
  `secret_token`.
- Supabase Vault: `api_url`, `cron_secret`; then migration 0005.
- Enable anonymous sign-ins and asymmetric JWT keys.

## 7. CI (GitHub Actions)
Web: lint, typecheck, Vitest, build. API: ruff, mypy, pytest.
Both: `python scripts/sync_shared.py --check` and
`python scripts/check_line_limit.py`.

## 8. Keep Supabase awake
`.github/workflows/keepalive.yml`, twice a week: call `/api/v1/health`, which
reads one row. Check the dashboard before the finale.

## 9. Backup plan
No free database backups: `npx supabase db dump` before events. Recorded video,
mobile data as well as venue Wi-Fi, rule planner if AI quota is gone.
Vercel trouble: deploy the API to Render free.

## 10. Release checklist
- [ ] Tests pass  - [ ] Env vars set  - [ ] Migrations applied
- [ ] Webhook and cron set  - [ ] Live URL tested on phone and laptop
- [ ] PWA installs  - [ ] No secret in bundle  - [ ] AI quota checked
