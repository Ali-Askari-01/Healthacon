# Screen and Responsive Specification

## Routes
| Route | Screen |
|---|---|
| `/` | landing: what it is, "Start" button |
| `/start/*` | language, consent, screening, about, body, medicines, family |
| `/home` | today |
| `/log` | log reading |
| `/safety` | low, emergency, very high |
| `/plan` | week plan |
| `/ate` | what I ate |
| `/reports` | chart and PDF |
| `/more/*` | medicines, family, ramadan, settings |

## Breakpoints (mobile first)
| Width | Layout | Navigation |
|---|---|---|
| < 640 px | one column | bottom bar, big centre "Log" |
| 640–1023 px | two-column cards | bottom bar |
| ≥ 1024 px | content max 1100 px, two or three columns | left side bar |

Design at 360 px first. Nothing scrolls sideways. Touch targets ≥ 48 px.

## Home
```
Phone                         Desktop
┌─────────────────┐   ┌────┬──────────────┬─────────────┐
│ Salam, Rukhsana │   │Nav │ Ring + Log   │ Today meals │
│   ◯ 112 mg/dL   │   │    │ Roti meter   │             │
│  [ Log sugar ]  │   │    │ Activity tip │ 7-day trend │
│ ●●●●●○○○○ 4/9   │   └────┴──────────────┴─────────────┘
│ Meals…          │
│ 🚶 Walk tip      │
└──[Home Plan + Reports More]
```
States: no reading yet, offline badge, low in last 24 h, doctor flag.

## Log reading
Large number, keypad (`inputmode="numeric"` on phones, keyboard on desktop),
tag chips, symptom chips, `HI` / `LO`, photo button. Photo path: camera or
file → spinner → "We read **112**. Correct?" Yes / Edit.

## Safety screen (full viewport, red header)
| Element | LOW | SEVERE_LOW | VERY_HIGH |
|---|---|---|---|
| Headline | Low sugar | Emergency | Very high sugar |
| Steps | Take fast sugar | Help needed now | Water; doctor today |
| Timer | 15:00 | none | none |
| Buttons | Recheck, Call family | Call 1122, Call family | Call doctor/family |

Buttons use `tel:` links; the number is also printed for desktop users.
Leaving asks for "I am safe" or a recheck.

## Other screens
- **Plan:** day strip, meal cards (grid on desktop), swap, total vs budget.
- **What I ate:** photo or text, quantity steppers, portion range.
- **Medicines:** list with days left; add form.
- **Family:** contacts, "Send Telegram link", status, toggles, alert history.
- **Reports:** 7 / 30 days, chart, stats, "Download PDF", "Share".
- **Ramadan:** screening, warning, Sehri and Iftar cards, timings.

## Install and permission prompts
- After the first successful reading, offer "Add to home screen".
  iPhone needs written steps: Share → Add to Home Screen.
- Ask for notifications only after a tap on "Remind me".

## Onboarding rules
- One question group per screen with a progress bar.
- "Do you take insulin or a sugar-lowering tablet such as glibenclamide or
  gliclazide?" Yes / No / Not sure. It cannot be skipped.
- Family and medicines can be skipped.

## Required states for every data screen
Loading skeleton · empty with one action · error with retry · offline with
cached data and a badge.
