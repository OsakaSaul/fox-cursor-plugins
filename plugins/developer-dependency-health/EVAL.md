# Evaluation notes: developer-dependency-health

Date: 2026-12-06. Status: PARTLY RUN.

How this was checked: the skill steps were followed by hand against the live tools named below (not by the editor itself), and every tool name in the plugin was checked against the servers' own tool lists. The manifest passes the Cursor template validator.

- check_still_shipping (free) with Stripe: source https://stripe.com/changelog.rss, newest entries dated 2026-12-03, 2026-12-02 and 2026-11-23, each with a link.
- release_history costs 50 credits and huggingface_model 5 credits; not run. Deprecations and security advisories are not read by any tool, and the plugin says so.

What this does not prove: how a particular editor's agent words its answers. The plugin's rule tells it to cite links, say 'not checked' when a search did not run, and give no verdict.
