---
name: vet-investor-before-taking-money
description: Check an investor's filings, claimed firm and claimed board seats before a founder takes money or shares a deal. Use when the user names an investor.
---

# Vet an investor

Steps
1. Get the investor's first and last name, the firm they say they invest through (legal name if known) and up to five board seats they claim.
2. Call vet_investor with name, firm and board_seats. If it returns several people, show the candidates and ask which one is meant, then call again with that person's identifier (sec_cik). A call that returns candidates is not charged.
3. Report: listed companies and funds or private companies where filings name the person, whether the claimed firm and board seats appear in those filings, each fact with its link and date, and the plain verdict line the tool returned (quote it as the tool's line).
4. A name with no filing is "nothing found", not a clearance. Say so.

Rules for every answer from these tools:
- Give the record's date and its source link with every fact. A fact without a link is not reported.
- A name is not an identifier. Two businesses can share a name. If several match, list them and ask which one is meant; never pick one for the user.
- "Nothing found under this name" is not a warning sign and not a clearance. Many sound businesses have no such record.
- A search that did not run, or a tool that returned an error or a limit message, is "not checked". Never report it as "nothing found".
- Give no verdict: do not call a business or a person safe, risky, trustworthy or a scam, and give no score of your own. Say what is on record and what the user can still check.
- Do not use these records for decisions about credit, employment, housing or insurance.
