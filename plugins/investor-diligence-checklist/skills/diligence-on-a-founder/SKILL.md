---
name: diligence-on-a-founder
description: Fill a diligence checklist on a founder or executive before investing. Use when the user pastes a bio and names the company.
---

# Diligence on a founder

Steps
1. Get the person's name, the company, the bio text or the main claims.
2. Call vet_person (server foxapis-connect) with name, claims, company and title.
3. Call search_form_d_filers (server foxapis-free) with the company's exact name to list its private raises.
4. Checklist, every line linked or "not checked": each claim and the register that decided it; the company's filings; previous companies named in the claims.
5. A claim no register covers is "not checked", never "false".
