---
name: check-one-employer
description: Check whether one employer has a layoff notice on file. Use when the user names a company.
---

# Check one employer

Steps
1. Call search_layoff_notices (server foxapis-free) with the exact employer name.
2. Count notices only where the employer name matches; set look-alikes apart.
3. Report date, state and link for each. "Nothing found" is not proof of no layoff.
