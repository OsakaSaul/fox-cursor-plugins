# foxplug-changelog

Turn what you ship into drafts: record a work session, list your drafts, and draft changelog entries from commits. Everything is a draft until you approve it; nothing posts by itself. Needs a FoxPlug agent key.

## Install

In the editor's plugin panel add this repository (https://github.com/OsakaSaul/fox-cursor-plugins) and pick foxplug-changelog, or copy the folder plugins/foxplug-changelog into your local plugins folder.

## Install by store

- Cursor Marketplace: /add-plugin foxplug-changelog
- Claude Code: /plugin marketplace add OsakaSaul/fox-cursor-plugins , then /plugin install foxplug-changelog@fox-plugins
- GitHub Copilot CLI: copilot plugin marketplace add OsakaSaul/fox-cursor-plugins , then copilot plugin install foxplug-changelog@fox-plugins
- Codex: codex plugin marketplace add OsakaSaul/fox-cursor-plugins , then pick foxplug-changelog
- Gemini CLI: gemini extensions install https://github.com/OsakaSaul/fox-cursor-plugins (installs the fox-family bundle); one plugin: copy plugins/foxplug-changelog and run gemini extensions install on that folder
- Cline and others: see llms-install.md in the repository root

Links: Cursor https://foxplug.com/?utm_source=cursor_marketplace&utm_medium=listing , Claude Code https://foxplug.com/?utm_source=claude_code_marketplace&utm_medium=listing , Codex https://foxplug.com/?utm_source=codex_plugins&utm_medium=listing , Copilot https://foxplug.com/?utm_source=copilot_plugins&utm_medium=listing , Gemini CLI https://foxplug.com/?utm_source=gemini_cli&utm_medium=listing

## What is inside

- 2 skills: draft-changelog-from-commits, record-a-work-session
- 2 commands: /changelog, /record-work
- 1 rule that makes the agent cite the record link, say "not checked" when a search did not run, and give no verdict
- MCP servers: foxplug

Needs a FoxPlug agent key (FOXPLUG_AGENT_KEY).

Tools used: record_work, log_update, list_drafts, set_plan, check_drift (11 tools in all). Make an agent key in FoxPlug: Settings, Your code, Make an agent key; it starts with fpk_ and is shown once.

## Honest limits

Records show what was filed under a name; they do not show who a person or business is, and a missing record is neither a warning nor a clearance. No score and no verdict is given. The tools are not for decisions about credit, employment, housing or insurance.

Made by one developer. Part of the Fox family: FoxAPIs, MentionFox, FoxPlug and GetFoxChat. https://foxplug.com/?utm_source=cursor_marketplace&utm_medium=listing

Licence: MIT.
