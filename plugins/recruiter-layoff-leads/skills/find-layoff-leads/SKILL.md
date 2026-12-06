---
name: find-layoff-leads
description: List recent layoff notices in a state above a headcount, newest first. Use when the user is a recruiter or a hiring manager looking for where talent may be freed up.
---

# Find layoff leads

Steps
1. Get the state (two letters), the earliest date and the smallest headcount that matters.
2. Call layoff_list (server foxapis) with state, date_from, min_employees and a small limit (10 to 20). It is paid per 10 rows: say so.
3. Show a table: employer, city, date, headcount, whether the notice says closure or layoff, effective date, link.
4. If has_more is true, offer the next page with the cursor.
5. Say which states are not covered: an empty answer for a state is not proof there were no layoffs.
