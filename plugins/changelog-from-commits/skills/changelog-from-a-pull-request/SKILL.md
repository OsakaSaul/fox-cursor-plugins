---
name: changelog-from-a-pull-request
description: Draft one changelog line from a pull request's title, description and diff. Use when a pull request merges.
---

# Changelog line from a pull request

Steps
1. Read the pull request title, body and changed files.
2. If the change is not visible to a user, say so and stop.
3. Write one line in plain words about what changed for the user. Do not invent numbers.
4. Call log_update (server foxplug) with the project and the line; it is saved as a draft. Link the pull request in the text only if the user asks.
