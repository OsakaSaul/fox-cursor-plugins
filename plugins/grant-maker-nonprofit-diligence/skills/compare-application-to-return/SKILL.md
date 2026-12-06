---
name: compare-application-to-return
description: Compare the figures in an application with the applicant's latest filed return. Use when the user pastes an application's budget or revenue.
---

# Compare an application with the filed return

Steps
1. Get the application figures (revenue, expenses, program share) and the period they claim.
2. Call nonprofit_vet with mode full for the EIN. It costs more than snapshot: tell the user first.
3. Put the two side by side, line by line, with the return's period and link. Say where they differ and by how much. A difference is a question for the applicant, not a finding against them: periods and definitions can differ.
