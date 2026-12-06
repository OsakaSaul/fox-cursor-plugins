---
name: check-a-claim-about-a-person
description: Check a claim about a person's role, credential or history against registers and a cited brief. Use when the user pastes a sentence about a named person.
---

# Check a claim about a person

Steps
1. Split the sentence into single checkable claims (role, employer, credential, year). List them back to the user.
2. For a credential or licence, call source_check (server mentionfox) with the name and the credential.
3. For several claims at once, call vet_person (server foxapis-connect) with the claims.
4. Report each claim: what the register or filing says, its link and date, or "not checked" with the reason.
5. End with the questions that remain, to put to the person or the organization.
