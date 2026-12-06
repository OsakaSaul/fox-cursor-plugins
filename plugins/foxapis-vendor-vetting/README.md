# foxapis-vendor-vetting

Check a vendor before you pay an invoice or depend on its service: dated public records (layoff notices, last Form D, executive departures, acquisition filing, changelog silence), each with its link. No score, no verdict.

## Install

In the editor's plugin panel add this repository (https://github.com/OsakaSaul/fox-cursor-plugins) and pick foxapis-vendor-vetting, or copy the folder plugins/foxapis-vendor-vetting into your local plugins folder.

## What is inside

- 2 skills: vet-vendor-before-paying, invoice-payee-check
- 2 commands: /vet-vendor, /check-payee
- 1 rule that makes the agent cite the record link, say "not checked" when a search did not run, and give no verdict
- MCP servers: foxapis-free, foxapis

Four lookups on the free server need no key. The paid-for tools use your own FoxAPIs key (set FOXAPIS_API_KEY when the editor asks); a free key with no card is at https://foxapis.com/trial/?utm_source=cursor_marketplace&utm_medium=listing and calls spend credits from your plan.

Tools used: search_sec_company_ids, search_form_d_filers, search_layoff_notices (free, no key), vendor_risk (needs a key).

## Honest limits

Records show what was filed under a name; they do not show who a person or business is, and a missing record is neither a warning nor a clearance. No score and no verdict is given. The tools are not for decisions about credit, employment, housing or insurance.

Made by one developer. Part of the Fox family: FoxAPIs, MentionFox, FoxPlug and GetFoxChat. https://foxapis.com/?utm_source=cursor_marketplace&utm_medium=listing

Licence: MIT.
