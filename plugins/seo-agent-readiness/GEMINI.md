# seo-agent-readiness

Check that AI assistants can read your site: fetch one page under the names assistants use, read robots.txt for each, and check your llms.txt and agent files in the repository. Gives a fix for each problem found.

# Agent readiness rules

- Report which assistant names got the page and which did not, with the cause and fix the tool returned.
- The check visits from our server: a firewall that checks the sender's address may treat the real assistant differently. Say so.
- Never say an assistant will or will not mention the site: the check does not ask any assistant.
