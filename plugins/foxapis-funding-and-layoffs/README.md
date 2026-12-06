# foxapis-funding-and-layoffs

Find companies that just filed a private raise (Form D), state layoff notices, and leadership changes at listed companies: prospecting and due diligence lists, each row with its date and link.

## Install

In the editor's plugin panel add this repository (https://github.com/OsakaSaul/fox-cursor-plugins) and pick foxapis-funding-and-layoffs, or copy the folder plugins/foxapis-funding-and-layoffs into your local plugins folder.

## What is inside

- 3 skills: prospect-from-new-raises, layoff-due-diligence, executive-change-watch
- 2 commands: /new-raises, /layoff-notices
- 1 rule that makes the agent cite the record link, say "not checked" when a search did not run, and give no verdict
- MCP servers: foxapis-free, foxapis, foxapis-connect

Four lookups on the free server need no key. The paid-for tools use your own FoxAPIs key (set FOXAPIS_API_KEY when the editor asks); a free key with no card is at https://foxapis.com/trial/?utm_source=cursor_marketplace&utm_medium=listing and calls spend credits from your plan.

Tools used: search_layoff_notices (free), form_d_raise_list and layoff_list (key), find_executive_changes (sign-in).

## Honest limits

Records show what was filed under a name; they do not show who a person or business is, and a missing record is neither a warning nor a clearance. No score and no verdict is given. The tools are not for decisions about credit, employment, housing or insurance.

Made by one developer. Part of the Fox family: FoxAPIs, MentionFox, FoxPlug and GetFoxChat. https://foxapis.com/?utm_source=cursor_marketplace&utm_medium=listing

Licence: MIT.
