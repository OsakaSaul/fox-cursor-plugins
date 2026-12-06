# foxapis-developer-tools

Check a dependency before you adopt it: when a developer tool last shipped, a repository's release cadence and gaps, a model's licence and last update. Dated, with links.

## Install

In the editor's plugin panel add this repository (https://github.com/OsakaSaul/fox-cursor-plugins) and pick foxapis-developer-tools, or copy the folder plugins/foxapis-developer-tools into your local plugins folder.

## Install by store

- Cursor Marketplace: /add-plugin foxapis-developer-tools
- Claude Code: /plugin marketplace add OsakaSaul/fox-cursor-plugins , then /plugin install foxapis-developer-tools@fox-plugins
- GitHub Copilot CLI: copilot plugin marketplace add OsakaSaul/fox-cursor-plugins , then copilot plugin install foxapis-developer-tools@fox-plugins
- Codex: codex plugin marketplace add OsakaSaul/fox-cursor-plugins , then pick foxapis-developer-tools
- Gemini CLI: gemini extensions install https://github.com/OsakaSaul/fox-cursor-plugins (installs the fox-family bundle); one plugin: copy plugins/foxapis-developer-tools and run gemini extensions install on that folder
- Cline and others: see llms-install.md in the repository root

Links: Cursor https://foxapis.com/?utm_source=cursor_marketplace&utm_medium=listing , Claude Code https://foxapis.com/?utm_source=claude_code_marketplace&utm_medium=listing , Codex https://foxapis.com/?utm_source=codex_plugins&utm_medium=listing , Copilot https://foxapis.com/?utm_source=copilot_plugins&utm_medium=listing , Gemini CLI https://foxapis.com/?utm_source=gemini_cli&utm_medium=listing

## What is inside

- 3 skills: check-dependency-before-adopting, check-api-still-shipping, check-model-card
- 1 commands: /check-dependency
- 1 rule that makes the agent cite the record link, say "not checked" when a search did not run, and give no verdict
- MCP servers: foxapis-free, foxapis

Four lookups on the free server need no key. The paid-for tools use your own FoxAPIs key (set FOXAPIS_API_KEY when the editor asks); a free key with no card is at https://foxapis.com/trial/?utm_source=cursor_marketplace&utm_medium=listing and calls spend credits from your plan.

Tools used: check_still_shipping (free), release_history and huggingface_model (key).

## Honest limits

Records show what was filed under a name; they do not show who a person or business is, and a missing record is neither a warning nor a clearance. No score and no verdict is given. The tools are not for decisions about credit, employment, housing or insurance.

Made by one developer. Part of the Fox family: FoxAPIs, MentionFox, FoxPlug and GetFoxChat. https://foxapis.com/?utm_source=cursor_marketplace&utm_medium=listing

Licence: MIT.
