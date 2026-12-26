# Domain Model (OOP Design)

## 1. Classes
```mermaid
classDiagram
  class GlucoseReading { +id +valueMgdl +tag +symptoms +measuredAt }
  class ReadingClassifier { +classify(reading) ReadingClass }
  class RuleEngine { +evaluate(reading, ctx) RuleOutcome }
  class AdjustmentRule { <<interface>> +apply(ctx) BudgetDecision }
  class CarbBudget { +portions +start +floor +split() +reduce() +restore() }
  class MealPlanner { <<interface>> +plan(request) MealPlan }
  class PlanValidator { +validate(plan, budget) ValidationResult }
  RuleEngine --> ReadingClassifier
  RuleEngine --> "*" AdjustmentRule
  AdjustmentRule --> CarbBudget
  MealPlanner <|.. RuleBasedMealPlanner
  MealPlanner <|.. LlmMealPlanner
  LlmMealPlanner --> PlanValidator
  LlmMealPlanner --> RuleBasedMealPlanner : fallback
```

## 2. Value types
```ts
type ReadingTag = 'fasting'|'before_meal'|'after_meal'|'bedtime'|'random';
type ReadingClass =
  'SEVERE_LOW'|'LOW'|'IN_RANGE'|'ABOVE_TARGET'|'HIGH'|'VERY_HIGH';
type Symptom =
  'confusion'|'fainting'|'fits'|'shaking'|'sweating'|'dizzy'|'unwell';
type MealSlot = 'breakfast'|'lunch'|'dinner'|'snack'|'sehri'|'iftar';
interface MealItem { foodId: string; quantity: number } // 0.5 steps
interface RuleOutcome {
  readingClass: ReadingClass; actions: RuleAction[];
  budget?: BudgetDecision; doctorFlag: boolean;
  activity: ActivityAdvice; ruleVersion: string;
}
```

## 3. Ports (interfaces)
```ts
interface FoodRepository { all(): Promise<FoodItem[]> }
interface ReadingRepository {
  save(r: GlucoseReading): Promise<void>;
  recent(userId: string, days: number): Promise<GlucoseReading[]>;
}
interface AiProvider {
  readMeter(image: Base64): Promise<MeterRead>;
  recogniseFood(input: PlateInput): Promise<RecognisedItem[]>;
  proposePlan(prompt: PlanPrompt): Promise<unknown>;
}
interface AlertChannel { send(to: Recipient, msg: AlertMessage): Promise<SendResult> }
interface Clock { now(): Date; todayPkt(): string }
```

## 4. Patterns used
| Pattern | Where | Benefit |
|---|---|---|
| Strategy | `MealPlanner`, `AlertChannel` | swap behaviour freely |
| Chain of rules | `AdjustmentRule[]` by priority | add a rule without editing others |
| Repository | data access ports | test without a database |
| Adapter | `GeminiProvider`, `TelegramChannel` | change vendor in one file |
| Observer | domain events → `AlertService` | rules do not know about alerts |
| Factory | `container.ts` | one place to wire objects |
| Template method | `ReportBuilder` sections | consistent reports |

## 5. SOLID in practice
- **S:** one class, one reason to change, one file.
- **O:** new rule = new class + registration.
- **L:** every planner returns a validated plan or throws `PlanError`.
- **I:** small ports; no "god" repository.
- **D:** use cases receive interfaces in the constructor.

## 6. Domain events
`ReadingRecorded`, `SevereLowDetected`, `LowUnresolved`, `VeryHighDetected`,
`LoggingMissed`, `RefillDue`, `BudgetChanged`.

## 7. Invariants (enforced in constructors)
- Reading value 20–600, or a meter flag `HI`/`LO`.
- `floor ≤ portions ≤ start`.
- Plan total ≤ budget; each meal ≤ its allocation + 0.5.
- Quantities are positive multiples of 0.5.

## 8. Errors
`ValidationError`, `PlanError`, `AiUnavailableError`, `QuotaExceededError`.
Domain throws typed errors; use cases translate them to user messages.

## 9. What stays simple
No dependency-injection framework, no deep inheritance, no base classes used
only to share code. Prefer composition; use plain functions for pure maths.
