# Product Requirements Document (PRD)

Version 1.0 · 26 Dec 2026 · Owner: product lead

## 1. Vision
Every Pakistani with type 2 diabetes knows what to eat today and gets help
fast when sugar goes wrong.

## 2. Goals for the hackathon
- G1 One complete loop: log → classify → plan → alert → report.
- G2 Works on a mid-range Android phone, in Urdu and English.
- G3 Safety screen works with no internet.
- G4 Zero running cost.

## 3. Non-goals
- Medicine or insulin dose advice.
- Type 1 diabetes, pregnancy, children under 18.
- iOS release (Apple's developer account is paid).
- Play Store listing (registration fee). We share a signed APK.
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
| F2b | Meter photo reading | Should |
| F5 | Weekly plan | Should |
| F7 | Plate photo / "what I ate" | Should |
| F8 | Activity suggestions | Should |
| F10 | Refill reminders | Should |
| F12 | Ramadan mode (basic) | Could |
| F13 | Read-aloud of tips (device TTS) | Could |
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
| Meter photo read correctly | 8 of 10 demo photos | 90% |
| Logs 3+ times a week | n/a | 60% |
| Active at 12 weeks | n/a | 50% |
| Lows followed by a recheck | n/a | 80% |
| Users adding a family contact | n/a | 40% |
| Doctors find report useful | 2 informal reviews | 70% |

## 7. Dependencies
- Supabase free project.
- Google AI Studio free API key (18+ account).
- Telegram bot (free, from BotFather).
- Android Studio for local builds.

## 8. Assumptions
- Patient or a family member can use a smartphone.
- Glucometer readings are in mg/dL (mmol/L is detected and confirmed).
- A family member is willing to install Telegram.

## 9. Open questions
| Question | Owner | Needed by |
|---|---|---|
| HealthaCon criteria and submission format | Team | 28 Dec |
| Which clinician reviews rules | Team | 5 Jan |
| Is Telegram acceptable to target families | Pilot interviews | pilot |

## 10. Release criteria
- All Must items pass acceptance in [04](04-user-stories.md).
- Rule engine tests pass, including every boundary value.
- No secrets in the app bundle.
- Demo runs on a physical phone twice without a crash.
