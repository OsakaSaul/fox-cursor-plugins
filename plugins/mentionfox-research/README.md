# mentionfox-research

Cited research on people and companies from your editor: one-page briefs, credential checks, buyers with a filed reason to buy, and mention scans. Every claim has its source. Sign in to MentionFox.

## Install

In the editor's plugin panel add this repository (https://github.com/OsakaSaul/fox-cursor-plugins) and pick mentionfox-research, or copy the folder plugins/mentionfox-research into your local plugins folder.

## Install by store

- Cursor Marketplace: /add-plugin mentionfox-research
- Claude Code: /plugin marketplace add OsakaSaul/fox-cursor-plugins , then /plugin install mentionfox-research@fox-plugins
- GitHub Copilot CLI: copilot plugin marketplace add OsakaSaul/fox-cursor-plugins , then copilot plugin install mentionfox-research@fox-plugins
- Codex: codex plugin marketplace add OsakaSaul/fox-cursor-plugins , then pick mentionfox-research
- Gemini CLI: gemini extensions install https://github.com/OsakaSaul/fox-cursor-plugins (installs the fox-family bundle); one plugin: copy plugins/mentionfox-research and run gemini extensions install on that folder
- Cline and others: see llms-install.md in the repository root

Links: Cursor https://mentionfox.com/?utm_source=cursor_marketplace&utm_medium=listing , Claude Code https://mentionfox.com/?utm_source=claude_code_marketplace&utm_medium=listing , Codex https://mentionfox.com/?utm_source=codex_plugins&utm_medium=listing , Copilot https://mentionfox.com/?utm_source=copilot_plugins&utm_medium=listing , Gemini CLI https://mentionfox.com/?utm_source=gemini_cli&utm_medium=listing

## What is inside

- 4 skills: brief-before-the-meeting, verify-credentials, find-buyers-now, scan-brand-mentions
- 2 commands: /brief, /scan-mentions
- 1 rule that makes the agent cite the record link, say "not checked" when a search did not run, and give no verdict
- MCP servers: mentionfox



Tools used: get_snapshot, get_full_report, get_dossier, source_check, find_buyers_now, scan_for_mentions, get_my_recent_research, draft_follow_up, compare_people, enrich_person, export_report. MentionFox asks you to sign in the first time a tool runs; a personal access key also works.

## Honest limits

Records show what was filed under a name; they do not show who a person or business is, and a missing record is neither a warning nor a clearance. No score and no verdict is given. The tools are not for decisions about credit, employment, housing or insurance.

Made by one developer. Part of the Fox family: FoxAPIs, MentionFox, FoxPlug and GetFoxChat. https://mentionfox.com/?utm_source=cursor_marketplace&utm_medium=listing

Licence: MIT.
