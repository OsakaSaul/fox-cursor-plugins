---
name: executive-change-watch
description: Find who joined or left the leadership of a US listed company, from filings. Use when the user asks about a new chief executive, a departure or wants to monitor a company's leadership.
---

# Executive changes

Steps
1. Get a company (words from its name or its CIK), or a person's first and last name, and an optional filing date range.
2. Call find_executive_changes (server foxapis-connect, sign-in). Send page_size small (5 is the default); each row returned is charged.
3. Report the person, role, change type, effective date, the sentence the change was read from and the filing link.
4. Private companies are not covered and the reason someone left is not given: say so. Do not infer a reason.

For a repeat watch the tool can keep a cursor for the user: use after=auto, and tell the user that a poll with nothing new costs nothing.

Rules for every answer from these tools:
- Give the record's date and its source link with every fact. A fact without a link is not reported.
- A name is not an identifier. Two businesses can share a name. If several match, list them and ask which one is meant; never pick one for the user.
- "Nothing found under this name" is not a warning sign and not a clearance. Many sound businesses have no such record.
- A search that did not run, or a tool that returned an error or a limit message, is "not checked". Never report it as "nothing found".
- Give no verdict: do not call a business or a person safe, risky, trustworthy or a scam, and give no score of your own. Say what is on record and what the user can still check.
- Do not use these records for decisions about credit, employment, housing or insurance.
