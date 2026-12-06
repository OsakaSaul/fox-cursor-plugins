---
name: check-bio-claims
description: Check the claims in a founder's, executive's or expert's published bio against public registers. Use when the user pastes a bio and asks if it holds up before a deal or a partnership.
---

# Check the claims in a bio

Steps
1. Get the person's full name, the bio text or three to ten statements, their employer if the claims name one, and the role or profession claimed (it decides which register is searched).
2. Call vet_person with name, claims, company and title.
3. Report each claim with the verdict the tool returned (confirmed, partly confirmed, not found), the register that decided it and the link. List what could not be checked.
4. A claim no register covers is "not checked", never "false".

Not for hiring, credit, housing or insurance decisions: say so if the user's purpose looks like one of those.

Rules for every answer from these tools:
- Give the record's date and its source link with every fact. A fact without a link is not reported.
- A name is not an identifier. Two businesses can share a name. If several match, list them and ask which one is meant; never pick one for the user.
- "Nothing found under this name" is not a warning sign and not a clearance. Many sound businesses have no such record.
- A search that did not run, or a tool that returned an error or a limit message, is "not checked". Never report it as "nothing found".
- Give no verdict: do not call a business or a person safe, risky, trustworthy or a scam, and give no score of your own. Say what is on record and what the user can still check.
- Do not use these records for decisions about credit, employment, housing or insurance.
