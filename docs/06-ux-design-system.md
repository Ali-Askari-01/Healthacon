# UX and Design System

## 1. References studied (Pinterest, 26 Dec 2026)
| Search | Pattern we adopt |
|---|---|
| diabetes tracker app ui design | Large ring around the latest reading; time-in-range band on charts |
| meal planner app ui green minimal | Soft green, cream background, meal cards, week day strip |
| elderly friendly health app ui large buttons | Big tiles, few choices, friendly illustration |
| urdu app ui design mobile | Deep green and gold; generous line height for Nastaliq |

We borrow patterns, not artwork. All assets are our own or openly licensed.

## 2. Principles
1. One thing per screen.
2. Readable without glasses.
3. Words, icon and colour together.
4. Familiar food language, no medical jargon.
5. Calm by default, loud only for danger.

## 3. Colour tokens
| Token | Light | Use |
|---|---|---|
| primary | #0F766E | buttons, active tab |
| primarySoft | #D9F0EA | selected chips |
| background | #F7F5EF | screens |
| surface | #FFFFFF | cards |
| ink | #16302B | text |
| inkMuted | #51635F | secondary text |
| accent | #E9A23B | treats, highlights |
| ok | #15803D | IN_RANGE |
| caution | #92600A | ABOVE_TARGET |
| warn | #B4440E | HIGH |
| danger | #B91C1C | VERY_HIGH, LOW, SEVERE_LOW |

Check text contrast reaches 4.5:1. Dark mode is out of scope.

## 4. Type
| Role | English | Urdu | Size / line |
|---|---|---|---|
| Reading value | Inter Bold | digits in Inter | 56 / 64 |
| Title | Inter SemiBold | Noto Nastaliq Urdu | 24 / 34 (Urdu 24 / 48) |
| Body | Inter | Noto Nastaliq Urdu | 18 / 28 (Urdu 18 / 38) |
| Caption | Inter | Noto Nastaliq Urdu | 15 / 22 (Urdu 16 / 32) |

Both fonts are free (SIL OFL). Load both with `next/font`. Use `rem` so browser zoom to 200% works.

## 5. Spacing and shape
8-point grid. Page padding 16 (phone), 32 (desktop). Card radius 20. Button
height 56. Minimum touch target 48 × 48 px. Colours are CSS variables used
through Tailwind CSS.

## 6. Signature element: the roti meter
The day's budget is a row of small round "roti" tokens. Eaten portions are
filled, remaining are outlined. Text below: "4 of 9 portions left".

## 7. Components
| Component | Notes |
|---|---|
| ReadingRing | value, status colour, icon, label, time |
| RotiMeter | tokens + text |
| MealCard | meal name, dishes, portions, swap |
| PrimaryButton | full width, one per screen |
| ChoiceTile | large tap option for onboarding |
| Chip | tags and symptoms |
| StatusBanner | icon + message + action |
| TrendChart | points, shaded 70–180 band |
| Keypad | large digits for reading entry |
| EmptyState | illustration + one action |

## 8. Voice and copy
Warm, short, respectful ("aap"). Say what to do, not what went wrong.
| Avoid | Use |
|---|---|
| "Hyperglycemia detected" | "Sugar is high today" |
| "Invalid input" | "Enter a number from 20 to 600" |
| "You failed to log" | "Ready when you are" |

## 9. Accessibility
- Screen-reader labels on every control.
- Never rely on colour alone.
- `dir="rtl"` in Urdu; use logical classes (`ms-`, `me-`, `start-`, `end-`).
- Charts and numbers stay left-to-right.
- Optional read-aloud (browser speech; Urdu voice varies by device).
- Keyboard reachable, visible focus ring, semantic HTML.
- Safety screens use `role="alert"`; vibrate where the browser allows.
