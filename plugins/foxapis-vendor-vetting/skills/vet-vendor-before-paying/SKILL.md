---
name: vet-vendor-before-paying
description: Check what public records are filed for a vendor before the user pays an invoice, signs, or builds on its service. Use when the user names a vendor, supplier or API provider and asks if it is safe to pay or depend on.
---

# Vet a vendor before paying or depending on it

When to use: the user is about to pay an invoice, sign a contract or build on a service, and names the company.

Steps
1. Ask for the exact legal or trading name and, if known, its website domain. Do not guess either.
2. Look for the company's identifier: call search_sec_company_ids (server foxapis-free) with the name. Several filers with similar names: list them with their dates and links and ask which one is meant.
3. If the user has a FoxAPIs key set, call vendor_risk once with the domain and the company name (server foxapis). It returns five dated checks: layoff notices, time since the last Form D, executive departures, an acquisition filing, silence on the public changelog. Each shows a sign, no sign or "could not be checked".
4. If there is no key, call search_layoff_notices and search_form_d_filers on foxapis-free instead and say which of the five checks were not run.
5. Report: the name searched, the day, then one short line per check with its date and link, then what was not checked.
6. Add what the user can still do: confirm bank details with the vendor through a channel they already trust, and read the linked records.

Do not say the vendor is safe or risky. Say what is on record.

Rules for every answer from these tools:
- Give the record's date and its source link with every fact. A fact without a link is not reported.
- A name is not an identifier. Two businesses can share a name. If several match, list them and ask which one is meant; never pick one for the user.
- "Nothing found under this name" is not a warning sign and not a clearance. Many sound businesses have no such record.
- A search that did not run, or a tool that returned an error or a limit message, is "not checked". Never report it as "nothing found".
- Give no verdict: do not call a business or a person safe, risky, trustworthy or a scam, and give no score of your own. Say what is on record and what the user can still check.
- Do not use these records for decisions about credit, employment, housing or insurance.
