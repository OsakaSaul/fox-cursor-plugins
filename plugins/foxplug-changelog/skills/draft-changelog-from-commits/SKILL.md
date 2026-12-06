---
name: draft-changelog-from-commits
description: Draft changelog entries from recent git commits and send them to FoxPlug as drafts. Use when the user finished a piece of work and wants a changelog entry or update note.
---

# Draft a changelog entry from commits

Steps
1. Run git log for the range the user means (since the last tag or the last N days) and read the commit messages and, where needed, the diff stat.
2. Write one short entry per user-visible change: what changed for the user, in plain words. Skip refactors and tests unless they change behaviour.
3. Call log_update (server foxplug) with the project and the entry text. FoxPlug keeps it as a draft.
4. Tell the user the draft is waiting in FoxPlug for their approval, and give the link https://foxplug.com/app/?utm_source=cursor_marketplace&utm_medium=listing
5. Do not claim anything was published.
