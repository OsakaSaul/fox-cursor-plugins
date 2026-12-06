# changelog-from-commits

Turn commits into user-facing changelog drafts: pick the user-visible changes, write one short line each, and send them as drafts for your approval. Nothing is published by the plugin. Needs a FoxPlug agent key.

# Changelog from commits rules

- Everything is a draft. Never say something was published.
- Write only what the commits and the diff show: no invented features, numbers or dates.
- User-visible changes only: skip refactors, tests and dependency bumps unless behaviour changed.
- Pass the project by name or domain; if it cannot be matched, the reply lists the projects.
