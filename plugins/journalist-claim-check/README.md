# journalist-claim-check

Check a claim before you publish it: a person's credentials, a company's filings, and what was said about it, each with its source. Gives the sources and the gaps, never a ruling on whether the claim is true.

## Install

In the editor's plugin panel add this repository (https://github.com/OsakaSaul/fox-cursor-plugins) and pick journalist-claim-check, or copy the folder plugins/journalist-claim-check into your local plugins folder.

## Install by store

- Cursor Marketplace: /add-plugin journalist-claim-check
- Claude Code: /plugin marketplace add OsakaSaul/fox-cursor-plugins , then /plugin install journalist-claim-check@fox-plugins
- GitHub Copilot CLI: copilot plugin marketplace add OsakaSaul/fox-cursor-plugins , then copilot plugin install journalist-claim-check@fox-plugins
- Codex: codex plugin marketplace add OsakaSaul/fox-cursor-plugins , then pick journalist-claim-check
- Gemini CLI: gemini extensions install https://github.com/OsakaSaul/fox-cursor-plugins (installs the fox-family bundle); one plugin: copy plugins/journalist-claim-check and run gemini extensions install on that folder
- Cline and others: see llms-install.md in the repository root

Links: Cursor https://mentionfox.com/?utm_source=cursor_marketplace&utm_medium=listing , Claude Code https://mentionfox.com/?utm_source=claude_code_marketplace&utm_medium=listing , Codex https://mentionfox.com/?utm_source=codex_plugins&utm_medium=listing , Copilot https://mentionfox.com/?utm_source=copilot_plugins&utm_medium=listing , Gemini CLI https://mentionfox.com/?utm_source=gemini_cli&utm_medium=listing

## What is inside

- 2 skills: check-a-claim-about-a-person, check-a-claim-about-a-company
- 1 commands: /check-claim
- 1 rule that makes the agent cite the record link, say "not checked" when a search did not run, and give no verdict
- MCP servers: foxapis-free, foxapis-connect, mentionfox



Tools used: source_check (MentionFox, sign in), vet_person (FoxAPIs sign-in server), search_* (free).

## Honest limits

Records show what was filed under a name; they do not show who a person or business is, and a missing record is neither a warning nor a clearance. No score and no verdict is given. The tools are not for decisions about credit, employment, housing or insurance.

Made by one developer. Part of the Fox family: FoxAPIs, MentionFox, FoxPlug and GetFoxChat. https://mentionfox.com/?utm_source=cursor_marketplace&utm_medium=listing

Licence: MIT.
