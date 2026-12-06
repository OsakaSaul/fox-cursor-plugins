# founder-launch-checklist

Plan a product launch from data: where to launch (a live list of directories with price model and review wait), the best hour for a Show HN post, and whether AI assistants can read your page. Numbers with dates.

## Install

In the editor's plugin panel add this repository (https://github.com/OsakaSaul/fox-cursor-plugins) and pick founder-launch-checklist, or copy the folder plugins/founder-launch-checklist into your local plugins folder.

## Install by store

- Cursor Marketplace: /add-plugin founder-launch-checklist
- Claude Code: /plugin marketplace add OsakaSaul/fox-cursor-plugins , then /plugin install founder-launch-checklist@fox-plugins
- GitHub Copilot CLI: copilot plugin marketplace add OsakaSaul/fox-cursor-plugins , then copilot plugin install founder-launch-checklist@fox-plugins
- Codex: codex plugin marketplace add OsakaSaul/fox-cursor-plugins , then pick founder-launch-checklist
- Gemini CLI: gemini extensions install https://github.com/OsakaSaul/fox-cursor-plugins (installs the fox-family bundle); one plugin: copy plugins/founder-launch-checklist and run gemini extensions install on that folder
- Cline and others: see llms-install.md in the repository root

Links: Cursor https://foxapis.com/?utm_source=cursor_marketplace&utm_medium=listing , Claude Code https://foxapis.com/?utm_source=claude_code_marketplace&utm_medium=listing , Codex https://foxapis.com/?utm_source=codex_plugins&utm_medium=listing , Copilot https://foxapis.com/?utm_source=copilot_plugins&utm_medium=listing , Gemini CLI https://foxapis.com/?utm_source=gemini_cli&utm_medium=listing

## What is inside

- 2 skills: plan-the-launch, check-a-show-hn-slot
- 1 commands: /launch-plan
- 1 rule that makes the agent cite the record link, say "not checked" when a search did not run, and give no verdict
- MCP servers: foxapis

Four lookups on the free server need no key. The paid-for tools use your own FoxAPIs key (set FOXAPIS_API_KEY when the editor asks); a free key with no card is at https://foxapis.com/trial/?utm_source=cursor_marketplace&utm_medium=listing and calls spend credits from your plan.

Tools used: launch_directories, showhn_best_time, ai_access_check (key). Needs your own FoxAPIs key for the data server (a free key with no card is at https://foxapis.com/trial/?utm_source=cursor_marketplace&utm_medium=listing). The free server needs no key; a call it cannot run is 'not checked'.

## Honest limits

Records show what was filed under a name; they do not show who a person or business is, and a missing record is neither a warning nor a clearance. No score and no verdict is given. The tools are not for decisions about credit, employment, housing or insurance.

Made by one developer. Part of the Fox family: FoxAPIs, MentionFox, FoxPlug and GetFoxChat. https://foxapis.com/?utm_source=cursor_marketplace&utm_medium=listing

Licence: MIT.
