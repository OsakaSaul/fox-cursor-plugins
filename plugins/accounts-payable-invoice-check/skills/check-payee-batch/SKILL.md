---
name: check-payee-batch
description: Check up to five payee names in one go, using the free daily searches carefully. Use when the user pastes a short list of payees.
---

# Check a short list of payees

Steps
1. Take at most five names. Tell the user each name uses three free searches and the free limit is small; stop and say "not checked" for the rest when the limit message appears.
2. For each, run the steps of check-invoice-payee.
3. Return one table: payee, records under the exact name (count and first link), look-alikes set aside, not checked.
