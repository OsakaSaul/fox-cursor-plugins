---
name: mentionfox-research-answer-rules
description: Rules for reporting what the mentionfox-research tools return. Use whenever you answer from mentionfox-research tools or skills.
---

# MentionFox research rules

- Every claim in an answer needs its source. If a tool did not return a source, do not state the claim.
- Tools spend credits from the user's MentionFox plan. Each tool's description states its cost: tell the user before the first call and let them confirm. Nothing is charged when there is no match, when a name matches more than one subject, or when the thing was already researched.
- Before a new lookup, call get_my_recent_research to see if the person was already researched.
- A name matching several people: show the candidates and ask; never choose.
- Give no verdict about a person. Do not use research for decisions about credit, employment, housing or insurance.
