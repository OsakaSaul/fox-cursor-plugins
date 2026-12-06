# changelog-from-commits

Turn commits into user-facing changelog drafts: pick the user-visible changes, write one short line each, and send them as drafts for your approval. Nothing is published by the plugin. Needs a FoxPlug agent key.

## Install

In the editor's plugin panel add this repository (https://github.com/OsakaSaul/fox-cursor-plugins) and pick changelog-from-commits, or copy the folder plugins/changelog-from-commits into your local plugins folder.

## Install by store

- Cursor Marketplace: /add-plugin changelog-from-commits
- Claude Code: /plugin marketplace add OsakaSaul/fox-cursor-plugins , then /plugin install changelog-from-commits@fox-plugins
- GitHub Copilot CLI: copilot plugin marketplace add OsakaSaul/fox-cursor-plugins , then copilot plugin install changelog-from-commits@fox-plugins
- Codex: codex plugin marketplace add OsakaSaul/fox-cursor-plugins , then pick changelog-from-commits
- Gemini CLI: gemini extensions install https://github.com/OsakaSaul/fox-cursor-plugins (installs the fox-family bundle); one plugin: copy plugins/changelog-from-commits and run gemini extensions install on that folder
- Cline and others: see llms-install.md in the repository root

Links: Cursor https://foxplug.com/?utm_source=cursor_marketplace&utm_medium=listing , Claude Code https://foxplug.com/?utm_source=claude_code_marketplace&utm_medium=listing , Codex https://foxplug.com/?utm_source=codex_plugins&utm_medium=listing , Copilot https://foxplug.com/?utm_source=copilot_plugins&utm_medium=listing , Gemini CLI https://foxplug.com/?utm_source=gemini_cli&utm_medium=listing

## What is inside

- 2 skills: changelog-from-a-release-range, changelog-from-a-pull-request
- 1 commands: /changelog-release
- 1 rule that makes the agent cite the record link, say "not checked" when a search did not run, and give no verdict
- MCP servers: foxplug

Needs a FoxPlug agent key (FOXPLUG_AGENT_KEY).

Tool used: log_update (record_work and list_drafts are in the sibling plugin foxplug-changelog). Make an agent key in FoxPlug: Settings, Your code, Make an agent key; it starts with fpk_ and is shown once.

## Honest limits

Records show what was filed under a name; they do not show who a person or business is, and a missing record is neither a warning nor a clearance. No score and no verdict is given. The tools are not for decisions about credit, employment, housing or insurance.

Made by one developer. Part of the Fox family: FoxAPIs, MentionFox, FoxPlug and GetFoxChat. https://foxplug.com/?utm_source=cursor_marketplace&utm_medium=listing

Licence: MIT.
