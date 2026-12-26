# Product Requirements Document (PRD)

Version 2.0 (web) · 26 Dec 2026 · Owner: product lead

## 1. Vision
Every Pakistani with type 2 diabetes knows what to eat today and gets help
fast when sugar goes wrong, from any phone or computer with a browser.

## 2. Goals for the hackathon
- G1 One complete loop: log → classify → plan → alert → report.
- G2 A responsive website: phone first, also tablet and desktop, Urdu and English.
- G3 Installable to the home screen; safety screen works with no internet
  after the first visit.
- G4 **Not one rupee spent** on build, hosting or tools.

## 3. Non-goals
- Medicine or insulin dose advice.
- Type 1 diabetes, pregnancy, children under 18.
- Native Android or iOS apps.
- A paid domain (we use the free `vercel.app` address).
- CGM or glucometer Bluetooth integration.
- Payments, marketplace, pharmacy dashboard.

## 4. Scope (MoSCoW)
| ID | Feature | Priority |
|---|---|---|
| F1 | Onboarding and consent | Must |
| F2 | Sugar logging (typed) | Must |
| F3 | Safety check and safety screen | Must |
| F4 | Daily meal plan | Must |
| F6 | Adaptive carb budget | Must |
| F9 | Family alerts (Telegram) | Must |
| F11 | Doctor PDF report | Must |
| F15 | Responsive, installable web app | Must |
| F2b | Meter photo reading | Should |
| F5 | Weekly plan | Should |
| F7 | Plate photo / "what I ate" | Should |
| F8 | Activity suggestions | Should |
| F10 | Refill reminders (web push) | Should |
| F12 | Ramadan mode (basic) | Could |
| F13 | Read-aloud of tips (browser speech) | Could |
| F14 | Voice input | Won't (now) |

**Cut order when late:** F13, F12, F7, F5, F2b.

## 5. Product rules
1. Plan carbohydrates, shown as portions, never as grams to the patient.
2. The app never changes medicine.
3. A low reading is a safety event before anything else.
4. Rules decide, AI explains.
5. One fasting reading a day is enough.
6. Every plan shows: "Your doctor's advice comes first."

## 6. Success metrics
| Metric | Hackathon target | Pilot hypothesis |
|---|---|---|
| Time to log a reading | under 10 s | under 10 s |
| Safety screen appears | under 1 s, offline | same |
| First load on a mid phone, 4G | under 3 s | same |
| Meter photo read correctly | 8 of 10 demo photos | 90% |
| Logs 3+ times a week | n/a | 60% |
| Lows followed by a recheck | n/a | 80% |
| Users adding a family contact | n/a | 40% |
| Doctors find report useful | 2 informal reviews | 70% |

## 7. Dependencies (all free)
GitHub · Vercel Hobby · Supabase Free · Google AI Studio key · Telegram bot.

## 8. Assumptions
- Patient or a family member can use a phone browser.
- Readings are in mg/dL (mmol/L is detected and confirmed).
- A family member is willing to install Telegram.

## 9. Open questions
| Question | Owner | Needed by |
|---|---|---|
| Does HealthaCon accept a web app? The concept said "mobile app" | Team | 27 Dec |
| Criteria and submission format | Team | 28 Dec |
| Which clinician reviews rules | Team | 5 Jan |

## 10. Release criteria
- All Must items pass acceptance in [04](04-user-stories.md).
- Rule tests pass in Python and TypeScript with the same test cases.
- No secrets in the browser bundle.
- Demo runs on the live URL, on a phone and a laptop, twice without a failure.
