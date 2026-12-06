# foxapis-people-and-investor-vetting

Check a bio's claims against public registers, an investor's filings before you take money, or a creator's public reach before you sponsor. Sign-in server; every fact with its record link.

## Install

In the editor's plugin panel add this repository (https://github.com/OsakaSaul/fox-cursor-plugins) and pick foxapis-people-and-investor-vetting, or copy the folder plugins/foxapis-people-and-investor-vetting into your local plugins folder.

## Install by store

- Cursor Marketplace: /add-plugin foxapis-people-and-investor-vetting
- Claude Code: /plugin marketplace add OsakaSaul/fox-cursor-plugins , then /plugin install foxapis-people-and-investor-vetting@fox-plugins
- GitHub Copilot CLI: copilot plugin marketplace add OsakaSaul/fox-cursor-plugins , then copilot plugin install foxapis-people-and-investor-vetting@fox-plugins
- Codex: codex plugin marketplace add OsakaSaul/fox-cursor-plugins , then pick foxapis-people-and-investor-vetting
- Gemini CLI: gemini extensions install https://github.com/OsakaSaul/fox-cursor-plugins (installs the fox-family bundle); one plugin: copy plugins/foxapis-people-and-investor-vetting and run gemini extensions install on that folder
- Cline and others: see llms-install.md in the repository root

Links: Cursor https://foxapis.com/?utm_source=cursor_marketplace&utm_medium=listing , Claude Code https://foxapis.com/?utm_source=claude_code_marketplace&utm_medium=listing , Codex https://foxapis.com/?utm_source=codex_plugins&utm_medium=listing , Copilot https://foxapis.com/?utm_source=copilot_plugins&utm_medium=listing , Gemini CLI https://foxapis.com/?utm_source=gemini_cli&utm_medium=listing

## What is inside

- 3 skills: check-bio-claims, vet-investor-before-taking-money, vet-creator-before-sponsoring
- 2 commands: /check-bio, /vet-investor
- 1 rule that makes the agent cite the record link, say "not checked" when a search did not run, and give no verdict
- MCP servers: foxapis-connect



Tools used: vet_person, vet_investor, vet_influencer. Sign in to FoxAPIs when the editor asks; no key is stored in this repo.

## Honest limits

Records show what was filed under a name; they do not show who a person or business is, and a missing record is neither a warning nor a clearance. No score and no verdict is given. The tools are not for decisions about credit, employment, housing or insurance.

Made by one developer. Part of the Fox family: FoxAPIs, MentionFox, FoxPlug and GetFoxChat. https://foxapis.com/?utm_source=cursor_marketplace&utm_medium=listing

Licence: MIT.
