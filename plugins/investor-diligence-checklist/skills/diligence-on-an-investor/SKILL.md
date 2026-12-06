---
name: diligence-on-an-investor
description: Fill a diligence checklist on an investor before a founder takes money. Use when the user names an investor and a proposed deal.
---

# Diligence on an investor

Steps
1. Get the investor's full name, the firm they invest through, and the board seats they claim.
2. Call vet_investor (server foxapis-connect) with name, firm and board_seats. Several candidates: show them, ask which, call again with the chosen identifier.
3. Fill the checklist, one line each, every line with a link or the words "not checked":
   - Filings name this person (companies, funds, dates)
   - The claimed firm appears in those filings
   - Each claimed board seat appears in a filing
   - Companies in the filings that are listed, and private
4. Add a "Not checked" section: references from other founders, the fund's own documents, sanctions lists, court records, who actually decides at the firm.
