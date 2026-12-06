---
name: vet-teaming-partner
description: Vet a company you may bid with on a federal contract. Use when the user names a prospective prime, sub or teaming partner.
---

# Vet a teaming partner

Steps
1. Get the company name, or the 12-character UEI if the user has it (exact).
2. Call govcon_vet (server foxapis) with mode snapshot. It starts a job and returns a job id.
3. Call govcon_vet_result with the job id. While the status is pending or running, wait about 15 seconds and call again; stop after about two minutes and say the result is not back yet.
4. Report the identifiers, the awards found and their dates and amounts, each with its link, and the sources it could not read.
5. A name with no awards is "nothing found under this name", not a finding against the company.
