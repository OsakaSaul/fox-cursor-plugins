---
name: prospect-from-new-raises
description: Build a list of companies that recently filed a private raise (Form D) in a state, industry or amount range. Use when the user wants fresh leads who just raised.
---

# Prospect from new raises

Steps
1. Ask for the state, the industry group (exact Form D wording, for example Biotechnology or Other Technology), the amount range and the filing dates (at most 93 days per search). Amount filters apply to the sold figure unless the user wants the offering size.
2. Call form_d_raise_list (server foxapis, needs a key). Use the filer-has-no-earlier-Form-D option when the user wants first-time raisers.
3. Present a table: company, state, filed amounts, filing date and the source link. Keep every link.
4. Say that the filing shows what was reported, not that money arrived, and that contacts and people's names are not part of this list.

Rules for every answer from these tools:
- Give the record's date and its source link with every fact. A fact without a link is not reported.
- A name is not an identifier. Two businesses can share a name. If several match, list them and ask which one is meant; never pick one for the user.
- "Nothing found under this name" is not a warning sign and not a clearance. Many sound businesses have no such record.
- A search that did not run, or a tool that returned an error or a limit message, is "not checked". Never report it as "nothing found".
- Give no verdict: do not call a business or a person safe, risky, trustworthy or a scam, and give no score of your own. Say what is on record and what the user can still check.
- Do not use these records for decisions about credit, employment, housing or insurance.
