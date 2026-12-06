# accounts-payable-invoice-check

Before you pay an invoice from a payee you have not paid before, see what public records are filed under the exact name on it. Checks names, not bank details. Free tools; links on every fact.

## Install

In the editor's plugin panel add this repository (https://github.com/OsakaSaul/fox-cursor-plugins) and pick accounts-payable-invoice-check, or copy the folder plugins/accounts-payable-invoice-check into your local plugins folder.

## Install by store

- Cursor Marketplace: /add-plugin accounts-payable-invoice-check
- Claude Code: /plugin marketplace add OsakaSaul/fox-cursor-plugins , then /plugin install accounts-payable-invoice-check@fox-plugins
- GitHub Copilot CLI: copilot plugin marketplace add OsakaSaul/fox-cursor-plugins , then copilot plugin install accounts-payable-invoice-check@fox-plugins
- Codex: codex plugin marketplace add OsakaSaul/fox-cursor-plugins , then pick accounts-payable-invoice-check
- Gemini CLI: gemini extensions install https://github.com/OsakaSaul/fox-cursor-plugins (installs the fox-family bundle); one plugin: copy plugins/accounts-payable-invoice-check and run gemini extensions install on that folder
- Cline and others: see llms-install.md in the repository root

Links: Cursor https://foxapis.com/?utm_source=cursor_marketplace&utm_medium=listing , Claude Code https://foxapis.com/?utm_source=claude_code_marketplace&utm_medium=listing , Codex https://foxapis.com/?utm_source=codex_plugins&utm_medium=listing , Copilot https://foxapis.com/?utm_source=copilot_plugins&utm_medium=listing , Gemini CLI https://foxapis.com/?utm_source=gemini_cli&utm_medium=listing

## What is inside

- 2 skills: check-invoice-payee, check-payee-batch
- 1 commands: /check-payee
- 1 rule that makes the agent cite the record link, say "not checked" when a search did not run, and give no verdict
- MCP servers: foxapis-free



Free tools only; no key needed. A search the free server cannot run (for example the daily limit) is reported as not checked.

## Honest limits

Records show what was filed under a name; they do not show who a person or business is, and a missing record is neither a warning nor a clearance. No score and no verdict is given. The tools are not for decisions about credit, employment, housing or insurance.

Made by one developer. Part of the Fox family: FoxAPIs, MentionFox, FoxPlug and GetFoxChat. https://foxapis.com/?utm_source=cursor_marketplace&utm_medium=listing

Licence: MIT.
