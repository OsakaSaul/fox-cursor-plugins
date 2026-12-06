---
name: check-ai-access
description: Check whether AI assistants can fetch a page, and why not. Use when the user asks if their site is visible to AI assistants.
---

# Check AI access to a page

Steps
1. Get the page address (a product or pricing page, not only the home page).
2. Call ai_access_check (server foxapis) with it. It costs a few credits: say so.
3. Report a table: assistant name, what it is, got the page or not, robots.txt rule, cause, fix.
4. Say whether the page needs scripts to fill in. Say the firewall caveat from the rule.
