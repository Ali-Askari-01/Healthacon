# Alerts and Reminders

## 1. Channels (all free to run)
| Channel | Automatic | Needs |
|---|---|---|
| Telegram bot | yes | family installs Telegram and presses Start |
| WhatsApp share (`wa.me`) | no, patient taps | WhatsApp |
| SMS composer | no, patient taps | carrier charge applies |
| Phone call (`tel:`) | no | call credit |
| Local notification | yes, on patient phone | permission |

Honest limit: automatic alerts reach only linked Telegram contacts. The app
must show "Family not linked — alerts will not be sent" until linked.

## 2. Linking
1. Patient adds contact and gives sharing consent.
2. `link-telegram` returns a one-time link (24 h).
3. Patient sends it by WhatsApp.
4. Family presses Start → webhook stores the chat id and confirms.
5. `/stop` unlinks at any time.

## 3. Alert types
| Type | Trigger | Dedupe key |
|---|---|---|
| SEVERE_LOW | on record | reading id |
| LOW_UNRESOLVED | recheck still low, or none by 30 min | first low reading id |
| VERY_HIGH | on record | user + day |
| MISSED_LOG | 2 full days without a reading | user + last reading day |
| WEEKLY | Sunday evening | user + ISO week |
| REFILL | 3 days before run-out, optional | medicine + run-out day |

## 4. Message template
```
Shakar Saathi alert
Rukhsana's sugar was LOW: 62 mg/dL at 7:05 AM.
Please call and check she has taken sugar and rechecked.
If she is confused or unconscious call 1122.
This is not a medical diagnosis.
```
Templates exist in both languages, chosen by contact language (default the
patient's). Send the minimum data needed.

## 5. Delivery
- Insert alert row first; the unique dedupe key prevents duplicates.
- Retry up to 3 times with backoff; then mark `failed` and show it in the app.
- `followups` job runs every 5 minutes.
- A recheck reading of 70 or more closes the follow-up.

## 6. Local reminders (patient)
| Reminder | Schedule |
|---|---|
| Fasting reading | daily, user time (default 07:00) |
| Recheck | 15 minutes after a low |
| Medicine | per medicine times |
| Refill | run-out date minus 3 days |
| Walk | after dinner, only if activity allowed |
| Sehri / Iftar | Ramadan, from prayer times |

Reschedule all after edits and on app start. Android may delay alarms in
battery saver: the recheck screen also shows a live countdown.

## 7. Alert fatigue
No family alerts for HIGH or ABOVE_TARGET. At most one MISSED_LOG per gap.
Quiet hours never suppress SEVERE_LOW or LOW_UNRESOLVED.
