# AI Logic Simulation — MindPatch (Stage 4)

No live AI model is built; the planner logic is mapped via flowchart, rules and a
simulated behavior log (Google Sheets model).

## 1. Inputs
- Mood score (1–5, from emoji slider)
- Screen time (hrs, split by day-part: morning/afternoon/evening/night)
- Time of day, wake/sleep routine
- Nudge response history (accepted / snoozed / skipped)

## 2. Rules (examples)
- IF mood < 3 AND screen_time > 2 hrs → suggest a 20-min break (breathing walk).
- IF usage in 22:00–01:00 > threshold → schedule wind-down at 21:30 (journal + sleep reminder).
- IF screen time high 3+ consecutive days → streak-recovery challenge + gentle notification.
- IF habit missed yesterday → gentle recovery prompt. **No reset, no shame.**

## 3. Pseudocode
```
EVERY morning:
  plan = []
  IF mood_log.yesterday < 3 AND screentime.yesterday.evening > 2h:
      plan += Break(type=breathing_walk, duration=20min, time=detected_peak)
  IF usage(window=22:00–01:00) > threshold 3 days running:
      plan += WindDown(journal_prompt + sleep_reminder, time=21:30)
  IF habit.missed_yesterday: plan += gentle_recovery(habit)
  schedule(plan)

ON nudge_response after 5 days:
  adapt: shift nudge timing toward user's accepted hours
         prefer accepted activity types
         soften tone if skip-rate > 60%
```

## 4. Decision flowchart
See `ai_flowchart.png` (reproducible in draw.io) — or render from this file's logic.

## 5. Simulated behavior log (7 days) — illustrative data
| Day | Mood | Screen time | Peak window | Nudge sent | Response | Adaptation learned |
|-----|------|-------------|-------------|------------|----------|--------------------|
| Mon | 2 | 5.5 h | 23:00–01:00 | 20-min breathing walk | Accepted | Evening nudges land well |
| Tue | 3 | 4.0 h | 22:30–00:30 | Wind-down journal | Snoozed | — |
| Wed | 4 | 3.0 h | 21:00–22:00 | 5-min stretch | Accepted | Short breaks preferred |
| Thu | 2 | 6.2 h | 23:30–01:30 | Tech-free walk | Skipped | Tone too wordy? |
| Fri | 3 | 3.5 h | 22:00–23:00 | Breathing 5 min | Accepted | Short + calm tone works |
| Sat | 4 | 2.5 h | — | — | — | Low-usage day: no nudge (correct restraint) |
| Sun | 5 | 2.0 h | — | Weekly summary + garden bloom | Accepted | Reward cadence validated |

## 6. Adaptation after 5 days
- Nudge timing shifts toward 21:00–22:00 (highest acceptance window).
- Messages shortened after skip-rate spike on day 4.
- Nudges suppressed on naturally low-usage days.

## 7. Future integrations
Sentiment analysis on journal text · wearable sleep/HRV data · calendar sync
(to avoid nudging during exams or meetings).
