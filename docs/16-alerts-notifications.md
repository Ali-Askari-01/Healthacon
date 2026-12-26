# Alerts and Reminders

## 1. Channels (all free)
| Channel | Automatic | Reaches | Needs |
|---|---|---|---|
| Telegram bot | yes | family | Telegram, press Start |
| Web push | yes | patient | permission; iPhone: added to home screen |
| WhatsApp `wa.me` | no, tap | family | WhatsApp |
| `sms:` / `tel:` | no, tap | family | phone with credit |
| On-screen timer | yes, while open | patient | — |

Honest limits: show "Family not linked — alerts will not be sent" until linked.
Web push can be late or blocked, and never reaches an offline device.

## 2. Telegram linking
Add contact with consent → create one-time link (24 h) → patient sends it →
family presses Start → webhook stores chat id. `/stop` unlinks.

## 3. Alert types
| Type | Trigger | Dedupe key |
|---|---|---|
| SEVERE_LOW | on record | reading id |
| LOW_UNRESOLVED | recheck still low, or none by 30 min | first reading id |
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
Urdu and English. If a reading syncs late, the message shows its real time and
says it was sent late.

## 5. Delivery
Insert the alert row (unique key) before sending. Retry up to 3 times, then
mark `failed` and show it. The `due` job claims follow-ups with
`update … returning` so two runs cannot both send.

## 6. Patient reminders (web push)
| Reminder | When |
|---|---|
| Fasting reading | daily, default 07:00 |
| Recheck | 15 minutes after a low |
| Medicine | per medicine time |
| Refill | run-out minus 3 days |
| Sehri / Iftar | Ramadan |

The `due` job runs every 5 minutes, so a push may be up to 5 minutes late.
**The 15-minute recheck relies on the on-screen timer; push is a backup.**

## 7. Calendar fallback
Offer "Add to my calendar" (`.ics` file) for daily reminders on devices where
push is unavailable.

## 8. Alert fatigue
No family alerts for HIGH or ABOVE_TARGET. One MISSED_LOG per gap. Nothing
suppresses SEVERE_LOW or LOW_UNRESOLVED.
