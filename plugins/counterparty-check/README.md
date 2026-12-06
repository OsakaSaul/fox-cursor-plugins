# counterparty-check

Before you pay or partner with a business: see the public records filed under its name, each with its link. No score, no verdict, and a search that did not run says not checked. Free tools, no key. Open source.

## Install

In the editor's plugin panel add this repository (https://github.com/OsakaSaul/fox-cursor-plugins) and pick counterparty-check, or copy the folder plugins/counterparty-check into your local plugins folder.

## Install by store

- Cursor Marketplace: /add-plugin counterparty-check
- Claude Code: /plugin marketplace add OsakaSaul/fox-cursor-plugins , then /plugin install counterparty-check@fox-plugins
- GitHub Copilot CLI: copilot plugin marketplace add OsakaSaul/fox-cursor-plugins , then copilot plugin install counterparty-check@fox-plugins
- Codex: codex plugin marketplace add OsakaSaul/fox-cursor-plugins , then pick counterparty-check
- Gemini CLI: gemini extensions install https://github.com/OsakaSaul/fox-cursor-plugins (installs the fox-family bundle); one plugin: copy plugins/counterparty-check and run gemini extensions install on that folder
- Cline and others: see llms-install.md in the repository root

Links: Cursor https://foxapis.com/?utm_source=cursor_marketplace&utm_medium=listing , Claude Code https://foxapis.com/?utm_source=claude_code_marketplace&utm_medium=listing , Codex https://foxapis.com/?utm_source=codex_plugins&utm_medium=listing , Copilot https://foxapis.com/?utm_source=copilot_plugins&utm_medium=listing , Gemini CLI https://foxapis.com/?utm_source=gemini_cli&utm_medium=listing

## What is inside

- 2 skills: check-a-name, explain-not-checked
- 1 commands: /check-name
- 1 rule that makes the agent cite the record link, say "not checked" when a search did not run, and give no verdict
- MCP servers: foxapis-free



Tools used: search_sec_company_ids, search_form_d_filers, search_layoff_notices, check_still_shipping (all free, no key). Source code: https://github.com/OsakaSaul/counterparty-check

## Honest limits

Records show what was filed under a name; they do not show who a person or business is, and a missing record is neither a warning nor a clearance. No score and no verdict is given. The tools are not for decisions about credit, employment, housing or insurance.

Made by one developer. Part of the Fox family: FoxAPIs, MentionFox, FoxPlug and GetFoxChat. https://foxapis.com/?utm_source=cursor_marketplace&utm_medium=listing

Licence: MIT.
