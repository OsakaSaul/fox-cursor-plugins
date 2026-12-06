# developer-dependency-health

Audit the dependencies in a project file: for each chosen package when it last shipped, its release cadence, and a model's licence. Dated, with links. Says 'not tracked' where it cannot tell; never calls a package dead or safe.

# Dependency health rules

- Give the date of each release read and its link.
- A tool we do not track is "not tracked", never "abandoned".
- Quiet history is not proof a project is dead and busy history is not proof it is safe. Deprecation notices and security advisories are NOT read by these tools: list them as not checked and tell the user where to look.
- The free daily limit is small: pick the dependencies that matter and say which were skipped.
