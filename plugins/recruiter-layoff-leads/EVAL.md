# Evaluation notes: recruiter-layoff-leads

Date: 2026-12-06. Status: RAN LIVE.

How this was checked: the skill steps were followed by hand against the live tools named below (not by the editor itself), and every tool name in the plugin was checked against the servers' own tool lists. The manifest passes the Cursor template validator.

- layoff_list (key) with state CA, min_employees 100, limit 3: 3 rows, newest first, e.g. Chapala Berry Farms, Inc. (Watsonville, 228 employees, closure, notice date 2026-12-02, effective 2027-01-31) with the state file link; has_more true and a next_cursor; coverage note says not all states are covered. 10 credits.
- check-one-employer: search_layoff_notices (free) with Intel returned dated notices with links.

What this does not prove: how a particular editor's agent words its answers. The plugin's rule tells it to cite links, say 'not checked' when a search did not run, and give no verdict.
