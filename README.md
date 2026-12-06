# Fox family plugins for the Cursor Marketplace

Checks and workflows for your editor's agent, in one repository (a multi-plugin repository: see .cursor-plugin/marketplace.json). Each plugin has skills, commands, a rule that makes the agent cite the record link and say "not checked" instead of "nothing found", and an MCP configuration that points at the live servers. Free tools need no key.

| Plugin | What it does |
|---|---|
| foxapis-vendor-vetting | Check a vendor before you pay an invoice or depend on its service: dated public records (layoff notices, last Form D, executive departures, acquisition filing, changelog silence), each with its link. No score, no verdict. |
| foxapis-nonprofit-and-contractor-vetting | Check a US nonprofit before you donate or partner, and a US federal contractor before you bid, team or buy: status, filed figures, awards and flags, every fact with its record link. |
| foxapis-people-and-investor-vetting | Check a bio's claims against public registers, an investor's filings before you take money, or a creator's public reach before you sponsor. Sign-in server; every fact with its record link. |
| foxapis-funding-and-layoffs | Find companies that just filed a private raise (Form D), state layoff notices, and leadership changes at listed companies: prospecting and due diligence lists, each row with its date and link. |
| foxapis-developer-tools | Check a dependency before you adopt it: when a developer tool last shipped, a repository's release cadence and gaps, a model's licence and last update. Dated, with links. |
| mentionfox-research | Cited research on people and companies from your editor: one-page briefs, credential checks, buyers with a filed reason to buy, and mention scans. Every claim has its source. Sign in to MentionFox. |
| counterparty-check | Before you pay or partner with a business: see the public records filed under its name, each with its link. No score, no verdict, and a search that did not run says not checked. Free tools, no key. Open source. |
| foxplug-changelog | Turn what you ship into drafts: record a work session, list your drafts, and draft changelog entries from commits. Everything is a draft until you approve it; nothing posts by itself. Needs a FoxPlug agent key. |
| getfoxchat-site-chat | Add the GetFoxChat chat to a website: it reads the site's own pages and answers visitor questions with the source attached. This plugin guides the install; no keys, no MCP server. |
| procurement-vendor-onboarding | Run a new-vendor onboarding check end to end: identity, private raises, layoff notices and five dated warning checks, then a one-page file note that lists what was checked and what was not. Every fact has its link. |
| accounts-payable-invoice-check | Before you pay an invoice from a payee you have not paid before, see what public records are filed under the exact name on it. Checks names, not bank details. Free tools; links on every fact. |
| grant-maker-nonprofit-diligence | Check a grant applicant's nonprofit status against IRS records: exemption, the revocation list, the latest return, and whether the figures in the application match. Links on every fact; no verdict. |
| government-bidder-vetting | Vet a federal contractor or a teaming partner from the official award records: identifiers, awards, and what could not be checked. Handles the two-step job the check runs as. Links on every fact. |
| recruiter-layoff-leads | Find employers with recent state layoff notices in a state, with the date, headcount and the notice's link, so a recruiter knows where talent may be available. Employers only: no names of people. |
| sales-new-raise-prospecting | Find companies that just filed a first private raise in a state or industry, with the amount filed and the filing's link, as a prospect list. No contact details are invented. |
| investor-diligence-checklist | A diligence checklist for a founder about to take money, or for an investor checking a founder: filings, claimed firm and board seats, claims in a bio. Each line carries its record link or says not checked. |
| journalist-claim-check | Check a claim before you publish it: a person's credentials, a company's filings, and what was said about it, each with its source. Gives the sources and the gaps, never a ruling on whether the claim is true. |
| developer-dependency-health | Audit the dependencies in a project file: for each chosen package when it last shipped, its release cadence, and a model's licence. Dated, with links. Says 'not tracked' where it cannot tell; never calls a package dead or safe. |
| founder-launch-checklist | Plan a product launch from data: where to launch (a live list of directories with price model and review wait), the best hour for a Show HN post, and whether AI assistants can read your page. Numbers with dates. |
| seo-agent-readiness | Check that AI assistants can read your site: fetch one page under the names assistants use, read robots.txt for each, and check your llms.txt and agent files in the repository. Gives a fix for each problem found. |
| changelog-from-commits | Turn commits into user-facing changelog drafts: pick the user-visible changes, write one short line each, and send them as drafts for your approval. Nothing is published by the plugin. Needs a FoxPlug agent key. |
| fox-family | The best checks from the Fox family in one install: a business name, a vendor, a nonprofit, a bio's claims and a meeting brief, each with dated records and links. Free tools need no key. No score, no verdict. |

## Install by store

- Cursor: add this repository from the plugin panel, or /add-plugin fox-family
- Claude Code: /plugin marketplace add OsakaSaul/fox-cursor-plugins , then /plugin install fox-family@fox-plugins
- GitHub Copilot CLI: copilot plugin marketplace add OsakaSaul/fox-cursor-plugins , then copilot plugin install fox-family@fox-plugins
- Codex: codex plugin marketplace add OsakaSaul/fox-cursor-plugins (reads .agents/plugins/marketplace.json)
- Gemini CLI: gemini extensions install https://github.com/OsakaSaul/fox-cursor-plugins (the fox-family bundle)
- Cline and other MCP clients: llms-install.md

## Keys

- FoxAPIs free server: no key. Paid tools: your own key (FOXAPIS_API_KEY), free key with no card at https://foxapis.com/trial/?utm_source=cursor_marketplace&utm_medium=listing
- FoxAPIs sign-in server and MentionFox: the editor opens a sign-in the first time a tool runs.
- FoxPlug: an agent key (FOXPLUG_AGENT_KEY) made in FoxPlug.
No key is stored in this repository.

## Not included, and why

MentionFox Lens is a browser extension and Scriptsold is a stand-alone tool: neither has anything an editor agent can honestly do, so there is no plugin for them.

Made by one developer: FoxAPIs (https://foxapis.com/?utm_source=cursor_marketplace&utm_medium=listing), MentionFox, FoxPlug, GetFoxChat. Licence: MIT.
