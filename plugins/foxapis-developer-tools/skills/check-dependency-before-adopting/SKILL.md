---
name: check-dependency-before-adopting
description: Check a library, API or tool's release history before the user adds it. Use when the user is choosing a dependency and asks whether it is maintained.
---

# Check a dependency before adopting it

Steps
1. Ask for the tool's name and, for a GitHub project, its owner/name.
2. Call check_still_shipping (server foxapis-free) with the product name. It gives the dates of the latest public releases of tools we track.
3. For a GitHub repository, if the user has a key set, call release_history (server foxapis) with owner/name: releases in the last 90 days, typical gap, longest gap and a plain sentence.
4. Report the timeline with dates and links. Then list what the user can still check: open issues, security advisories, the licence, who maintains it.

Do not call the project dead, alive, safe or risky.
