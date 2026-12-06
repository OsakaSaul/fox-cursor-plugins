---
name: onboard-new-vendor
description: Run the public-records part of onboarding a new supplier and write the file note. Use when the user names a vendor they are about to add to the approved list.
---

# Onboard a new vendor

Steps
1. Get the vendor's exact legal name, website domain and country. This check covers US records only; say so if the vendor is elsewhere.
2. Call search_sec_company_ids (server foxapis-free) with the name. Several filers: list them with dates and links and ask which one is meant. Do not pick.
3. Call search_form_d_filers and search_layoff_notices (foxapis-free) with the same name.
4. If a key is set, call vendor_risk (server foxapis) with the domain and the name. Report the five checks with their status. A check that could not run is "not checked".
5. Write the file note: Vendor, date of the check, identifier (or "none matched"), each record with date and link, the five checks, then a section "Not checked" (bank details, ownership, sanctions lists, insurance, references, financial statements) that the user must do another way.
6. End by saying the note is not an approval.
