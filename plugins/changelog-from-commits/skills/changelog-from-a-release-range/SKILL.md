---
name: changelog-from-a-release-range
description: Draft changelog lines for everything since the last tag. Use when the user is cutting a release.
---

# Changelog for a release range

Steps
1. Find the last tag (git describe --tags --abbrev=0) and read git log from it to HEAD, with the diff stat for unclear commits.
2. Group the changes: New, Improved, Fixed. One short plain-words line each, from the user's point of view. Drop internal changes.
3. Show the lines to the user and let them edit.
4. For each approved line call log_update (server foxplug) with the project and the text. Each is saved as a draft.
5. Tell the user the drafts wait for approval in FoxPlug. Do not say anything was published.
