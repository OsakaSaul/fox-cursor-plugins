---
name: layoff-due-diligence
description: List layoff notices for a company, a state or a period, or check one employer's notices. Use when the user asks about layoffs at a company before dealing with it, or wants all notices in a state.
---

# Layoff notices

Steps
1. One employer, no key: call search_layoff_notices (server foxapis-free) with the employer name. Rows under similar names are listed apart and not counted.
2. A state, a period or a size: call layoff_list (server foxapis, key needed) with state, company words, date_from, date_to and min_employees. Source can be state notices or listed-company filings.
3. Report each row with its date, employer, headcount if stated and its source link, newest first.
4. Say that not every state is covered, that a missing notice is not proof there was no layoff, and that the tool does not predict layoffs.

Rules for every answer from these tools:
- Give the record's date and its source link with every fact. A fact without a link is not reported.
- A name is not an identifier. Two businesses can share a name. If several match, list them and ask which one is meant; never pick one for the user.
- "Nothing found under this name" is not a warning sign and not a clearance. Many sound businesses have no such record.
- A search that did not run, or a tool that returned an error or a limit message, is "not checked". Never report it as "nothing found".
- Give no verdict: do not call a business or a person safe, risky, trustworthy or a scam, and give no score of your own. Say what is on record and what the user can still check.
- Do not use these records for decisions about credit, employment, housing or insurance.
