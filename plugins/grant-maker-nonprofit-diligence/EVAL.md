# Evaluation notes: grant-maker-nonprofit-diligence

Date: 2026-12-06. Status: NOT RUN LIVE (cost); shape checked against saved real answers.

How this was checked: the skill steps were followed by hand against the live tools named below (not by the editor itself), and every tool name in the plugin was checked against the servers' own tool lists. The manifest passes the Cursor template validator.

- nonprofit_vet snapshot and full cost 200 and 1500 credits; not spent. The skill's steps were checked against three real saved answers captured 2026-11-25 (a mid-size charity with a latest return, a charity on the automatic-revocation list with a high flag and link, a large charity): every field the skill reads (exemption, revocation list, latest return with period, flags with links, not-checked list) is present.
- Candidate handling (several matches, no figures) is documented in the tool's own description.

What this does not prove: how a particular editor's agent words its answers. The plugin's rule tells it to cite links, say 'not checked' when a search did not run, and give no verdict.
