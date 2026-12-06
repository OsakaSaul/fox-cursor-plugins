---
name: check-invoice-payee
description: Check the name on an invoice against public records before paying a new payee. Use when the user pastes an invoice or names who they are about to pay.
---

# Check the payee on an invoice

Steps
1. Take the payee name exactly as printed on the invoice. Also note the invoice date, amount and whether the payee is new or a changed detail on an old one.
2. Call search_sec_company_ids, search_form_d_filers and search_layoff_notices (server foxapis-free) with that exact name.
3. Count a record only when its name is the same as the name asked for. List look-alike names apart and count them for nothing.
4. Report: records under the exact name with date and link; "nothing under this exact name" where there is none, and say that is not a warning sign (many small payees file nothing); "not checked" for any search that did not run.
5. Always add: this does not check bank details or who sent the invoice. If the bank details or the contact changed, confirm by phone using a number you already hold, not the one on the invoice.
