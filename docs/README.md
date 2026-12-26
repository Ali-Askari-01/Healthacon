# Shakar Saathi — Documentation Index

A responsive web app for Pakistani adults with type 2 diabetes.
**Stack:** Next.js · FastAPI · Supabase · zero cost.
Built for HealthaCon. **Submit 31 Dec 2026. Finale 19 Jan 2027.**

## Read in this order
| # | File | What it answers |
|---|---|---|
| 01 | [Executive summary](01-executive-summary.md) | What and why, in one page |
| 02 | [PRD](02-prd.md) | What we build, priority, success |
| 03 | [Personas and journeys](03-personas-journeys.md) | Who uses it and how |
| 04 | [User stories](04-user-stories.md) | Acceptance criteria per feature |
| 05 | [Clinical rules](05-clinical-rules-spec.md) | Every medical threshold and rule |
| 06 | [Design system](06-ux-design-system.md) | Colours, type, components |
| 07 | [Screens](07-screens-spec.md) | Screen-by-screen layout |
| 08 | [TRD](08-trd.md) | Technical requirements and free stack |
| 09 | [Architecture](09-architecture.md) | Layers, data flow, folders |
| 10 | [Domain model (OOP)](10-domain-model-oop.md) | Classes and interfaces |
| 11 | [Database](11-database-design.md) | Tables |
| 12 | [Database security](12-database-security-rls.md) | Access rules and cron |
| 13 | [API](13-api-spec.md) | FastAPI endpoints |
| 14 | [AI design](14-ai-design.md) | Prompts, validation, fallbacks |
| 15 | [Food database](15-food-database.md) | Seed foods and sources |
| 16 | [Alerts and reminders](16-alerts-notifications.md) | Family alerts, notifications |
| 17 | [Security and privacy](17-security-privacy.md) | Threats, consent, data |
| 18 | [Test plan](18-test-plan.md) | What to test |
| 19 | [DevOps](19-devops-deployment.md) | Setup, build, release |
| 20 | [Coding standards](20-coding-standards.md) | How we write code |
| 21 | [Risk register](21-risk-register.md) | What can go wrong |
| 22 | [Business and pitch](22-business-pitch.md) | Revenue, demo, pitch |
| 23 | [Research notes](23-research-notes.md) | Sources and verified facts |

**Implementation plan:** [../plan/00-overview.md](../plan/00-overview.md)

## House rules
1. No file longer than 200 lines (docs and code).
2. Free services only.
3. Rules decide, AI explains.
4. Clinical values are `PLACEHOLDER` until a clinician signs them.
5. If code and docs disagree, fix one in the same change.

## Glossary
| Term | Meaning |
|---|---|
| Portion | 15 g carbohydrate |
| Fasting reading | First reading of the day, before food |
| Budget | Portions allowed for one day |
| Doctor flag | "Show this to your doctor" marker |
| PKT | Asia/Karachi timezone, used for all "days" |
