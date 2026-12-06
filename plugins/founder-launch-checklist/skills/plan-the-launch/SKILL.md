---
name: plan-the-launch
description: Build a launch checklist: directories to submit to, the best time for Show HN, and a page readiness check. Use when the user is about to launch a product.
---

# Plan the launch

Steps
1. Get the product's category (for example AI tools, dev tools, general launch) and its address.
2. Call launch_directories (server foxapis) with the category and a limit of 20. Show: name, price model, review wait, backlink type, submit address, when it was last checked.
3. Call showhn_best_time (server foxapis) with no arguments for the best day and hour (UTC). Report the share of past Show HN posts that reached 50 points at that time and the window of the data. Say it is not a forecast.
4. Call ai_access_check (server foxapis) with the product address and report which assistant names can read the page and the fix for each that cannot.
5. Output a dated checklist the user can tick off. Mark every submission "to do by you".
