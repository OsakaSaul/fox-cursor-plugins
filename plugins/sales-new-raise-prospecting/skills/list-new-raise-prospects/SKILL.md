---
name: list-new-raise-prospects
description: List companies with a fresh first-time Form D filing in a state or industry. Use when the user sells to funded early companies.
---

# List new-raise prospects

Steps
1. Get the state, the industry group (exact words as in the filing form, for example Biotechnology or Other Technology), a minimum amount and the period (at most 93 days).
2. Call form_d_raise_list (server foxapis) with first_time_only true, those filters and a small limit. It is paid per 10 rows: say so.
3. Show a table: company, city, filed date, amount sold and offering size as filed, year formed, link.
4. Say "first filing in our records" is not proof it is the company's first raise.
5. Offer to check one company with search_form_d_filers or vendor_risk before outreach.
