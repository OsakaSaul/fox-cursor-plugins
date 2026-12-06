---
name: check-a-claim-about-a-company
description: Check a claim about a company's funding, layoffs or filings. Use when the user pastes a sentence about a company.
---

# Check a claim about a company

Steps
1. Split the sentence into single checkable claims (raised money, cut jobs, public filing).
2. Call search_sec_company_ids, search_form_d_filers and search_layoff_notices (server foxapis-free) with the exact company name.
3. Report each claim against the records: found with date and link, nothing under this exact name (not proof it did not happen), or not checked.
4. Do not say a claim is true or false. Say what the records show and do not show.
