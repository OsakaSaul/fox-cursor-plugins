# Evaluation notes: journalist-claim-check

Date: 2026-12-06. Status: PARTLY RUN.

How this was checked: the skill steps were followed by hand against the live tools named below (not by the editor itself), and every tool name in the plugin was checked against the servers' own tool lists. The manifest passes the Cursor template validator.

- The company-claim skill uses only free tools and was exercised as above (search_sec_company_ids, search_layoff_notices, search_form_d_filers): results carry dates and links, and look-alike names are set aside by the skill.
- source_check (MentionFox) and vet_person need a sign-in; not run from here.

What this does not prove: how a particular editor's agent words its answers. The plugin's rule tells it to cite links, say 'not checked' when a search did not run, and give no verdict.
