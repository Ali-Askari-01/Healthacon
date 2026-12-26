# Coding Standards

## 1. Hard rules
- **No file over 200 lines** (code, SQL, docs).
- TypeScript strict, no `any`. Python fully type-hinted, `mypy` clean.
- No clinical number outside `shared/rules.config.json`.
- No user-facing string outside message files.
- No secret in the browser or in git.
- No paid service or library.

## 2. Naming
| Item | Style |
|---|---|
| React component and its file | `PascalCase.tsx` |
| TS function, variable | `camelCase` |
| Python module, function | `snake_case` |
| Python class | `PascalCase` |
| Database | `snake_case` |
| JSON over HTTP | `camelCase` (Pydantic aliases) |

## 3. Structure
- One public class or component per file.
- Routers only parse and respond; logic lives in services and domain.
- Pages only compose; logic lives in hooks.
- Domain imports no framework.
- Dependencies are injected.

## 4. Python example
```python
class HighStreakRule(AdjustmentRule):
    priority = 40

    def __init__(self, config: AdjustConfig) -> None:
        self._config = config

    def apply(self, ctx: RuleContext) -> RuleVerdict | None:
        if ctx.history.high_streak() < self._config.high_days_to_reduce:
            return None
        return RuleVerdict.reduce(1, reason="HIGH_STREAK")
```

## 5. React example
```tsx
export function RotiMeter({ total, used }: RotiMeterProps) {
  const t = useTranslations("home");
  return (
    <div role="img" aria-label={t("portionsLeft", { n: total - used })}>
      {Array.from({ length: total }, (_, i) => (
        <Roti key={i} filled={i < used} />
      ))}
    </div>
  );
}
```

## 6. Errors and comments
Raise typed errors in the domain; map them once. Never show a stack trace.
Comment why, not what; mark clinical placeholders `PLACEHOLDER`.

## 7. Tools (free)
ESLint, Prettier (`max-lines: 200`), Ruff, mypy, Vitest, pytest.
`scripts/check_line_limit.py` scans `web/src`, `api/app`, `api/tests`,
`supabase`, `scripts`, `docs`, `plan`.

## 8. Definition of done
Lint, types and tests pass · phone and desktop widths checked · both languages ·
offline and error state handled · docs updated.

## 9. AI coding agents
Give one phase file and its linked docs. One task at a time. Tests with code.
A person reviews safety code.
