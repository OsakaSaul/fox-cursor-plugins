# recruiter-layoff-leads

Find employers with recent state layoff notices in a state, with the date, headcount and the notice's link, so a recruiter knows where talent may be available. Employers only: no names of people.

## Install

In the editor's plugin panel add this repository (https://github.com/OsakaSaul/fox-cursor-plugins) and pick recruiter-layoff-leads, or copy the folder plugins/recruiter-layoff-leads into your local plugins folder.

## Install by store

- Cursor Marketplace: /add-plugin recruiter-layoff-leads
- Claude Code: /plugin marketplace add OsakaSaul/fox-cursor-plugins , then /plugin install recruiter-layoff-leads@fox-plugins
- GitHub Copilot CLI: copilot plugin marketplace add OsakaSaul/fox-cursor-plugins , then copilot plugin install recruiter-layoff-leads@fox-plugins
- Codex: codex plugin marketplace add OsakaSaul/fox-cursor-plugins , then pick recruiter-layoff-leads
- Gemini CLI: gemini extensions install https://github.com/OsakaSaul/fox-cursor-plugins (installs the fox-family bundle); one plugin: copy plugins/recruiter-layoff-leads and run gemini extensions install on that folder
- Cline and others: see llms-install.md in the repository root

Links: Cursor https://foxapis.com/?utm_source=cursor_marketplace&utm_medium=listing , Claude Code https://foxapis.com/?utm_source=claude_code_marketplace&utm_medium=listing , Codex https://foxapis.com/?utm_source=codex_plugins&utm_medium=listing , Copilot https://foxapis.com/?utm_source=copilot_plugins&utm_medium=listing , Gemini CLI https://foxapis.com/?utm_source=gemini_cli&utm_medium=listing

## What is inside

- 2 skills: find-layoff-leads, check-one-employer
- 1 commands: /layoff-leads
- 1 rule that makes the agent cite the record link, say "not checked" when a search did not run, and give no verdict
- MCP servers: foxapis-free, foxapis

Four lookups on the free server need no key. The paid-for tools use your own FoxAPIs key (set FOXAPIS_API_KEY when the editor asks); a free key with no card is at https://foxapis.com/trial/?utm_source=cursor_marketplace&utm_medium=listing and calls spend credits from your plan.

Tools used: layoff_list (key), search_layoff_notices (free). Needs your own FoxAPIs key for the data server (a free key with no card is at https://foxapis.com/trial/?utm_source=cursor_marketplace&utm_medium=listing). The free server needs no key; a call it cannot run is 'not checked'.

## Honest limits

Records show what was filed under a name; they do not show who a person or business is, and a missing record is neither a warning nor a clearance. No score and no verdict is given. The tools are not for decisions about credit, employment, housing or insurance.

Made by one developer. Part of the Fox family: FoxAPIs, MentionFox, FoxPlug and GetFoxChat. https://foxapis.com/?utm_source=cursor_marketplace&utm_medium=listing

Licence: MIT.
