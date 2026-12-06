# investor-diligence-checklist

A diligence checklist for a founder about to take money, or for an investor checking a founder: filings, claimed firm and board seats, claims in a bio. Each line carries its record link or says not checked.

## Install

In the editor's plugin panel add this repository (https://github.com/OsakaSaul/fox-cursor-plugins) and pick investor-diligence-checklist, or copy the folder plugins/investor-diligence-checklist into your local plugins folder.

## Install by store

- Cursor Marketplace: /add-plugin investor-diligence-checklist
- Claude Code: /plugin marketplace add OsakaSaul/fox-cursor-plugins , then /plugin install investor-diligence-checklist@fox-plugins
- GitHub Copilot CLI: copilot plugin marketplace add OsakaSaul/fox-cursor-plugins , then copilot plugin install investor-diligence-checklist@fox-plugins
- Codex: codex plugin marketplace add OsakaSaul/fox-cursor-plugins , then pick investor-diligence-checklist
- Gemini CLI: gemini extensions install https://github.com/OsakaSaul/fox-cursor-plugins (installs the fox-family bundle); one plugin: copy plugins/investor-diligence-checklist and run gemini extensions install on that folder
- Cline and others: see llms-install.md in the repository root

Links: Cursor https://foxapis.com/?utm_source=cursor_marketplace&utm_medium=listing , Claude Code https://foxapis.com/?utm_source=claude_code_marketplace&utm_medium=listing , Codex https://foxapis.com/?utm_source=codex_plugins&utm_medium=listing , Copilot https://foxapis.com/?utm_source=copilot_plugins&utm_medium=listing , Gemini CLI https://foxapis.com/?utm_source=gemini_cli&utm_medium=listing

## What is inside

- 2 skills: diligence-on-an-investor, diligence-on-a-founder
- 1 commands: /vet-investor-checklist
- 1 rule that makes the agent cite the record link, say "not checked" when a search did not run, and give no verdict
- MCP servers: foxapis-free, foxapis-connect



Tools used: vet_investor, vet_person (sign-in server), search_form_d_filers (free). Sign in to FoxAPIs when the editor asks.

## Honest limits

Records show what was filed under a name; they do not show who a person or business is, and a missing record is neither a warning nor a clearance. No score and no verdict is given. The tools are not for decisions about credit, employment, housing or insurance.

Made by one developer. Part of the Fox family: FoxAPIs, MentionFox, FoxPlug and GetFoxChat. https://foxapis.com/?utm_source=cursor_marketplace&utm_medium=listing

Licence: MIT.
