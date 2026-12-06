---
name: add-getfoxchat-to-a-site
description: Add the GetFoxChat chat script to a website project (plain HTML, Astro, Next.js, Nuxt, Docusaurus, Eleventy, WordPress theme). Use when the user wants a chat on their site.
---

# Add GetFoxChat to a site

The script is one tag:

<script src="https://getfoxchat.com/widget.js" data-site-id="YOUR_SITE_ID" defer></script>

Steps
1. Ask for the site ID from the user's GetFoxChat dashboard. If they have none, stop and point them to https://getfoxchat.com/
2. Find the project's shared layout or head: index.html, src/layouts/*.astro, app/layout.tsx, nuxt.config, docusaurus.config.js, an Eleventy base layout, or a WordPress theme footer.
3. Add the tag once, before the closing body tag (or in head with defer). In frameworks that escape HTML, use that framework's way of adding an external script (for example next/script, Nuxt app.head.script, Docusaurus scripts).
4. Start the dev server, open a public page and check the browser console for errors. Say what was seen.
5. For Astro, Docusaurus, Nuxt and Eleventy there are ready packages: https://github.com/OsakaSaul/getfoxchat-integrations
