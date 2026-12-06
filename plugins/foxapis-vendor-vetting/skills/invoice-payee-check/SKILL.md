---
name: invoice-payee-check
description: Look up the business named on an invoice in public records before paying it. Use when the user pastes an invoice, a payee name or a payment request.
---

# Check the payee on an invoice

When to use: the user shows an invoice or payment request and wants to know what is on record under the payee name.

Steps
1. Take the business name exactly as it is written on the invoice. Do not correct, extend or guess it.
2. Call search_sec_company_ids, search_form_d_filers and search_layoff_notices on foxapis-free, once each. Each uses one of the user's few free searches for the day.
3. Count a record for the business only when the filer or employer name matches the name asked for. Rows under similar names go in a separate list, counted for nothing.
4. Answer with: the name searched, the day, one section per source with its records and links, then what was not checked.
5. Say plainly that this does not check bank details, sanctions lists, court cases, credit or licences, and does not show who sent the invoice. The user should confirm bank details with the payee by phone using a number they already have, not one printed on the invoice.

Rules for every answer from these tools:
- Give the record's date and its source link with every fact. A fact without a link is not reported.
- A name is not an identifier. Two businesses can share a name. If several match, list them and ask which one is meant; never pick one for the user.
- "Nothing found under this name" is not a warning sign and not a clearance. Many sound businesses have no such record.
- A search that did not run, or a tool that returned an error or a limit message, is "not checked". Never report it as "nothing found".
- Give no verdict: do not call a business or a person safe, risky, trustworthy or a scam, and give no score of your own. Say what is on record and what the user can still check.
- Do not use these records for decisions about credit, employment, housing or insurance.
