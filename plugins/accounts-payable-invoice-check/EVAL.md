# Evaluation notes: accounts-payable-invoice-check

Date: 2026-12-06. Status: RAN LIVE (free tools).

How this was checked: the skill steps were followed by hand against the live tools named below (not by the editor itself), and every tool name in the plugin was checked against the servers' own tool lists. The manifest passes the Cursor template validator.

- search_layoff_notices (free) with Intel: several notices dated 2026-11-16 in California, each linking the state file; rows named 'Intel Corporation (SC-12)' and similar. The skill's exact-name rule counts names that match after the site code in brackets is dropped and sets look-alikes apart.
- search_sec_company_ids with Twilio returned one filer. For Intel the saved example from Counterparty Check shows INTEL CORP plus look-alike names, which the skill sets aside.
- The same rules are tested in code in the open Counterparty Check project.

What this does not prove: how a particular editor's agent words its answers. The plugin's rule tells it to cite links, say 'not checked' when a search did not run, and give no verdict.
