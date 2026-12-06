---
name: check-applicant-status
description: Check that a grant applicant is a US nonprofit in good standing with the IRS. Use when the user has an applicant name or EIN.
---

# Check an applicant's status

Steps
1. Get the EIN (exact) or the legal name and state. Prefer the EIN: a name can match several groups.
2. Call nonprofit_vet (server foxapis) with mode snapshot. If several organizations match it returns candidates with no figures: show them and ask which one.
3. Report: exemption status and ruling date, whether it is on the automatic-revocation list, and the latest return found with its period. Each fact with its link.
4. Say what is not checked: state charity registration, news, court records.
