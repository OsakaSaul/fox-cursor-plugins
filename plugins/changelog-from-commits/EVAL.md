# Evaluation notes: changelog-from-commits

Date: 2026-12-06. Status: NOT RUN LIVE (needs a FoxPlug agent key).

How this was checked: the skill steps were followed by hand against the live tools named below (not by the editor itself), and every tool name in the plugin was checked against the servers' own tool lists. The manifest passes the Cursor template validator.

- log_update is on the FoxPlug server and needs a key that only the account owner can make; not run. The skill uses the same tool and the same draft-only behaviour as the T3987 plugin foxplug-changelog.

What this does not prove: how a particular editor's agent words its answers. The plugin's rule tells it to cite links, say 'not checked' when a search did not run, and give no verdict.
