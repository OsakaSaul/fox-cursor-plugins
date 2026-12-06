# Evaluation notes: government-bidder-vetting

Date: 2026-12-06. Status: NOT RUN LIVE (cost).

How this was checked: the skill steps were followed by hand against the live tools named below (not by the editor itself), and every tool name in the plugin was checked against the servers' own tool lists. The manifest passes the Cursor template validator.

- govcon_vet costs 2000 credits for a snapshot; not spent. Checked: both tools exist on the data server (govcon_vet with company and mode; govcon_vet_result with job_id, free), and the polling steps follow the result tool's own description (pending or running: call again in about 15 seconds).

What this does not prove: how a particular editor's agent words its answers. The plugin's rule tells it to cite links, say 'not checked' when a search did not run, and give no verdict.
