---
name: review-agent-files-in-repo
description: Review a site repository's llms.txt, robots.txt, sitemap and agent manifest for gaps. Use when the user works in a site's repo.
---

# Review agent files in the repository

Steps
1. Look for llms.txt, llms-full.txt, robots.txt, sitemap.xml and any agent manifest in the repo's public folder. List which exist.
2. Read llms.txt: is there a one-line description, the main pages with one-line summaries, links that resolve in the repo's routes? Report each broken link by path.
3. Read robots.txt: do the rules for the assistant names block anything the user wants read?
4. Suggest additions, but do not write them without the user's go. Say what is not checked: how any assistant uses these files.
