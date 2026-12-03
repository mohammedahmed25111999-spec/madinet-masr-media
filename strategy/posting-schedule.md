# Posting schedule (approved by page owner on 2026-12-03)

Based on `facebook_organic` post reach, 2026-11-04 → 2026-12-03 (the Windsor plan only returns the last 30 days).

## Facebook feed posts: scheduled with `scheduled_publish_time`

| Slot | Cairo | UTC | Evidence |
|---|---|---|---|
| A | 20:00 | 18:00 | Best hour in normal-volume posts (median reach 117, n=3), and 1.22× the daily median during the hourly-posting days |
| B | 22:00 | 20:00 | Highest index during the hourly-posting days (1.26×). Normal-volume posts were mixed (median 29, one at 245) |
| C | 13:00 (next day) | 11:00 | 2nd best in normal-volume posts (12:00–13:00 median 54–75). Mornings 07:00–12:00 were the weakest in both data sets |

Each run schedules A and B for the same evening and C for 13:00 the next day.
A slot must be at least 10 minutes in the future. If it has passed, move that post to the next slot.

## At run time (cannot be scheduled through Windsor)
Reels, Stories (Facebook and Instagram) and all Instagram feed posts.
Suggested run time: about 19:30 Cairo (17:30 UTC), so these go out at the start of the evening peak.

## Weak hours (avoid)
07:00–12:00 and 14:00 Cairo.

## Weekday
Wednesday looked best and Saturday/Sunday weakest, but each weekday has only 1–7 posts. Not reliable yet.

## Weekly review
Each week, recompute median reach by Cairo hour and weekday. Leave out the hourly-posting days (2026-11-28 → 2026-12-01).
Move the slots toward the best hours and update this file.
