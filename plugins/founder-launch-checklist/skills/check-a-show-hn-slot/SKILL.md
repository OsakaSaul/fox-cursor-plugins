---
name: check-a-show-hn-slot
description: Check how a chosen weekday and hour has done for Show HN. Use when the user has a planned posting time.
---

# Check a Show HN slot

Steps
1. Convert the user's planned time to UTC and a weekday (0 = Sunday).
2. Call showhn_best_time with weekday and hour. Report the share that reached 50 and 100 points, the number of posts it is based on, and how it compares with the best slot.
3. Say a small number of posts makes the share rough.
