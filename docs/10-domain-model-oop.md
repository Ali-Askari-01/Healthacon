# Domain Model (OOP Design)

## 1. Classes (API, Python)
```mermaid
classDiagram
  class GlucoseReading { +id +value_mgdl +tag +symptoms +measured_at }
  class ReadingClassifier { +classify(reading) Classification }
  class RuleEngine { +evaluate(reading, ctx) RuleOutcome }
  class AdjustmentRule { <<abstract>> +apply(ctx) RuleVerdict }
  class CarbBudget { +portions +start +floor +split() +reduce() +restore() }
  class MealPlanner { <<abstract>> +plan(request) list~MealPlan~ }
  class PlanValidator { +validate(plan, budget) }
  class AlertService { +handle(event) }
  RuleEngine --> ReadingClassifier
  RuleEngine --> "*" AdjustmentRule
  AdjustmentRule --> CarbBudget
  MealPlanner <|-- RuleBasedMealPlanner
  MealPlanner <|-- LlmMealPlanner
  LlmMealPlanner --> PlanValidator
  LlmMealPlanner --> RuleBasedMealPlanner : fallback
  AlertService --> "*" AlertChannel
```

## 2. Value types
```python
class ReadingClass(StrEnum):
    SEVERE_LOW = "SEVERE_LOW"; LOW = "LOW"; IN_RANGE = "IN_RANGE"
    ABOVE_TARGET = "ABOVE_TARGET"; HIGH = "HIGH"; VERY_HIGH = "VERY_HIGH"

@dataclass(frozen=True)
class Classification:
    reading_class: ReadingClass
    emergency_call: bool = False

@dataclass(frozen=True)
class MealItem:
    food_id: str
    quantity: float  # steps of 0.5
```

## 3. Ports
```python
class ReadingRepository(Protocol):
    def add(self, reading: GlucoseReading) -> bool: ...   # False if exists
    def recent(self, days: int) -> list[GlucoseReading]: ...

class AiProvider(Protocol):
    async def read_meter(self, image: bytes) -> MeterRead: ...
    async def recognise_food(self, data: PlateInput) -> list[RecognisedItem]: ...
    async def propose_plan(self, prompt: PlanPrompt) -> dict: ...

class AlertChannel(Protocol):
    async def send(self, to: Recipient, message: AlertMessage) -> SendResult: ...

class Clock(Protocol):
    def now(self) -> datetime: ...
    def today_pkt(self) -> date: ...
```
Repositories are built **per request with the verified user id**, so a query
without a user is impossible to write by accident.

## 4. Patterns
| Pattern | Where |
|---|---|
| Strategy | `MealPlanner`, `AlertChannel` |
| Rules by priority | `AdjustmentRule` list |
| Repository | data access |
| Adapter | `GeminiProvider`, `TelegramChannel`, `WebPushChannel` |
| Domain events | `SevereLowDetected` → `AlertService` |
| Factory | FastAPI dependencies wire objects |
| Template method | `ReportBuilder` sections |

## 5. SOLID
One class per file and per job; new rule = new class; every planner returns a
valid plan or raises `PlanError`; small protocols; services receive
interfaces through the constructor.

## 6. Invariants
Value 20–600 or meter flag `HI`/`LO` · `floor ≤ portions ≤ start` · plan total
≤ budget · each meal ≤ allocation + 0.5 · quantity multiple of 0.5.

## 7. Errors
`ValidationError`, `PlanError`, `AiUnavailableError`, `QuotaExceededError`.
One FastAPI handler maps them to HTTP responses.

## 8. Web side
React function components and hooks; no class components. Classes only where
there is state and behaviour: `ApiClient`, `Outbox`, `PushManager`.
`classify()` in `web/src/lib/rules/` is a pure function that must pass
`shared/rule-vectors.json`.
