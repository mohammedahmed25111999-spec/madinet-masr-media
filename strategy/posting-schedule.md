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

## Weekly review 2026-12-07 (Mon)

Data: `facebook_organic` post reach (excluding 2026-11-28 → 2026-12-01 hourly-posting days).

| Cairo hour | Posts | Mean reach | Median |
|---|---|---|---|
| 12:00–13:00 | 9 | 64 | 31 |
| 14:00 | 3 | 42 | 40 |
| 16:00 | 7 | 22 | 22 |
| 19:00 (reels at run time) | 3 | 14 | 14 |
| 20:00 | 6 | 58 | 29 |
| 22:00 | 5 | 27 | 27 |

This week only (Dec 2–6): 13:00 avg 23, 20:00 avg 25, 22:00 avg 25: no clear winner.
Weekday: Tue/Wed best (median 50–52), Sat/Sun weakest (18–22); most Tue/Wed posts are from November, so it is mixed with a time-of-year effect.

Reach per FB post fell from 53 (Nov 23–27, 11 posts) to 22 (Dec 2–6, 20 posts).

### Decisions for week of 2026-12-08
- Keep the slots at 20:00 and 13:00 (next day).
- Drop the 22:00 slot for one week as a test: 2 scheduled FB feed posts + 1 reel a day. Compare reach per post next Monday.
- Suggested run time: about 19:30 Cairo, so the reel and stories go out closer to the 20:00 peak (reels published at ~19:15 averaged 14 reach).
