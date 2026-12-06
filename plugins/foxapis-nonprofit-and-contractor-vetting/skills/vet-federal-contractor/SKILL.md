---
name: vet-federal-contractor
description: Check a US federal contractor's award history, active contracts and registration before the user bids, teams or buys. Use when the user names a government contractor, a UEI or a CAGE code.
---

# Vet a federal contractor

Steps
1. Ask for the company name (3 to 120 characters), or a 12-character UEI or a 5-character CAGE code.
2. Call govcon_vet with mode snapshot. It returns a job id, not the answer.
3. Call govcon_vet_result with that job id. While the status is pending or running, wait about 15 seconds and call it again; stop after 8 tries and say the job did not finish.
4. When the status is done, report: five years of award totals, the biggest and active contracts with recompete windows, officers if returned, and the verdict line the tool made by fixed rules, each fact with its record link.
5. Use mode full only when the user asks for by-year, by-agency tables, subcontracts or set-asides.

The verdict line comes from the tool's fixed rules. Quote it as the tool's line and add no judgement of your own.

Rules for every answer from these tools:
- Give the record's date and its source link with every fact. A fact without a link is not reported.
- A name is not an identifier. Two businesses can share a name. If several match, list them and ask which one is meant; never pick one for the user.
- "Nothing found under this name" is not a warning sign and not a clearance. Many sound businesses have no such record.
- A search that did not run, or a tool that returned an error or a limit message, is "not checked". Never report it as "nothing found".
- Give no verdict: do not call a business or a person safe, risky, trustworthy or a scam, and give no score of your own. Say what is on record and what the user can still check.
- Do not use these records for decisions about credit, employment, housing or insurance.
