---
name: qualify-one-prospect
description: Check one prospect's filing before outreach. Use when the user picks a company from a list.
---

# Qualify one prospect

Steps
1. Call search_form_d_filers (server foxapis-free) with the exact name and list each filing with date and link.
2. Call search_sec_company_ids to get the identifier. Several filers: ask which one.
3. Give the user three facts they can open with in a first message, taken only from the filing (date, size as filed, state).
