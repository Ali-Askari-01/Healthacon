# Coding Standards

## 1. Hard rules
- **No file over 200 lines** (code, SQL, docs). Split before you reach it.
- Strict TypeScript; no `any` (use `unknown` and narrow).
- No clinical number outside `rules.config.json`.
- No user-facing string outside `i18n`.
- No secret in the app or in git.

## 2. Naming
| Item | Style |
|---|---|
| Class, type, component | `PascalCase` |
| File with a class or component | same as its name |
| Function, variable | `camelCase` |
| Constant | `UPPER_SNAKE` |
| Database | `snake_case` |
| Route files | Expo Router convention |

## 3. Structure
- One public class or component per file.
- Screens only compose; logic lives in hooks and use cases.
- `core` imports nothing from the app or Supabase.
- Dependencies are injected through constructors.

## 4. OOP guidance
Use classes for things with behaviour and state (rules, planners, channels,
repositories). Use plain types for data and plain functions for pure maths.
Composition over inheritance.

## 5. Example
```ts
export class HighStreakRule implements AdjustmentRule {
  readonly priority = 40;
  constructor(private readonly config: RuleConfig) {}

  apply(ctx: RuleContext): BudgetDecision | null {
    const streak = ctx.history.highStreakDays();
    if (streak < this.config.adjust.highDaysToReduce) return null;
    return ctx.budget.reduce(1, 'HIGH_STREAK');
  }
}
```

## 6. Errors
Throw typed errors in the domain. Catch at the use case. Never swallow an
error silently; never show a stack trace to users.

## 7. Comments
Explain why, not what. Mark clinical placeholders with `// PLACEHOLDER`.

## 8. Tools
ESLint, Prettier, `max-lines: 200`, `max-lines-per-function: 40` as a warning,
`import/no-restricted-paths` to protect `core`.

## 9. Line-limit check
`scripts/check-line-limit.mjs` walks `apps`, `packages`, `supabase`, `docs`,
`plan`; skips `node_modules`, `android`, generated copies and lockfiles; exits
1 if any file has more than 200 lines. Run it in CI.

## 10. Definition of done
Typecheck, lint, tests pass · both languages · offline and error state
handled · docs updated · tried on a phone.

## 11. Working with AI coding agents
Give one phase file plus the docs it links. Ask for tests with the code.
Review safety code by hand. Commit after each task.
