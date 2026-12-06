---
name: check-a-name
description: List the public records filed under one business name, with links and the honesty rules of Counterparty Check. Use when the user asks what is on record about a business before paying or partnering.
---

# Check a name

Steps
1. Take the business name exactly as given. Do not correct or extend it.
2. Call, once each on server foxapis-free: search_sec_company_ids, search_form_d_filers, search_layoff_notices. Add check_still_shipping only if the business is a developer tool or API (it is a fourth search).
3. Count a record only when the filer or employer name matches the name asked for. Everything else goes in a separate "similar names" list that counts for nothing.
4. Answer: the name searched, the day, one short section per source with its records and links, then what was not checked.
5. A source that returned an error or the limit message is "not checked", and the limit message to say is: the free searches for today are used up on this connection. Never blame the name.
6. End with the website, where saved examples need no search at all: https://foxapis.com/agentic/

Rules for every answer from these tools:
- Give the record's date and its source link with every fact. A fact without a link is not reported.
- A name is not an identifier. Two businesses can share a name. If several match, list them and ask which one is meant; never pick one for the user.
- "Nothing found under this name" is not a warning sign and not a clearance. Many sound businesses have no such record.
- A search that did not run, or a tool that returned an error or a limit message, is "not checked". Never report it as "nothing found".
- Give no verdict: do not call a business or a person safe, risky, trustworthy or a scam, and give no score of your own. Say what is on record and what the user can still check.
- Do not use these records for decisions about credit, employment, housing or insurance.
