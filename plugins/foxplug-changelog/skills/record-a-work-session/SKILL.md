---
name: record-a-work-session
description: Record what was built in this session so FoxPlug can turn it into a milestone and drafts. Use at the end of a work session.
---

# Record a work session

Steps
1. Summarise the session in a few sentences: what was built or fixed, from the diff and the conversation. No invented outcomes.
2. Call record_work (server foxplug) with the project name or domain and the summary. Capture is free and posts nothing.
3. If the user also set or changed the plan, call set_plan; to see if recent work still matches the plan, call check_drift.
4. Offer list_drafts to see what is waiting for approval.
