# Posting schedule (approved by page owner on 2026-12-01)

Facebook photo posts are spread across the day with `scheduled_publish_time`.
They are not all published at run time.
The first post may go out at run time if its slot has already passed.

Reels, Stories and Instagram posts cannot be scheduled through Windsor, so they are published at run time.

## Current slots (Cairo time, UTC+2)

| Slot | Cairo | UTC | Evidence (Nov 2026, normal-volume posts only) |
|---|---|---|---|
| 1 | 13:00 | 11:00 | 12:00–13:00 posts averaged 76–88 reach |
| 2 | 20:00 | 18:00 | 20:00 posts averaged 126 reach (best) |
| 3 | 22:30 | 20:30 | 22:00–23:00 posts averaged 90–108 reach |

Weak slots were 14:00 (avg 42) and 17:00 (avg 35).
The sample is small (about 20 posts), and data from Nov 28 onward is distorted by the flood of hourly posts.

## Weekly review

Each week, recompute average reach and engagement by Cairo hour and weekday from `facebook_organic` post data.
Leave out flood periods.
Move the slots toward the best-performing hours and update this file.
