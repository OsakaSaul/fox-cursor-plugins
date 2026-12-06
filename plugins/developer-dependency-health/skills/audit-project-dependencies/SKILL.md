---
name: audit-project-dependencies
description: Read a project's dependency file and check when the most important dependencies last shipped. Use when the user asks if their dependencies are maintained.
---

# Audit a project's dependencies

Steps
1. Read the project file (package.json, requirements.txt, pyproject.toml, Cargo.toml or go.mod). List direct dependencies only.
2. Ask the user to confirm up to eight that matter most (the free server allows few searches a day). Name the rest as "not checked: skipped".
3. For each, call check_still_shipping (server foxapis-free) with the product name. Not tracked: say "not tracked".
4. If a key is set and the dependency is a GitHub project, call release_history (server foxapis) with owner/name for the cadence and longest gap. It costs more: say so.
5. Table: dependency, latest release date, link, cadence if read, status (read / not tracked / not checked).
6. Then a "Not checked" section: deprecations, security advisories, licence changes, open issues. Say where to read each (the project's own releases and advisories pages).
