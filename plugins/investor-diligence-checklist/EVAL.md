# Evaluation notes: investor-diligence-checklist

Date: 2026-12-06. Status: NOT RUN LIVE (sign-in server).

How this was checked: the skill steps were followed by hand against the live tools named below (not by the editor itself), and every tool name in the plugin was checked against the servers' own tool lists. The manifest passes the Cursor template validator.

- vet_investor and vet_person are on the sign-in server, which needs a person to sign in; not run from here. The skill uses the same call shapes as the T3987 plugin foxapis-people-and-investor-vetting (name, firm, board_seats; name, claims, company, title).

What this does not prove: how a particular editor's agent words its answers. The plugin's rule tells it to cite links, say 'not checked' when a search did not run, and give no verdict.
