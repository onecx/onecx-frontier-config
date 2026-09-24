# onecx-frontier-config

Central configuration for **OneCX Frontier** — the multi-role ticket refinement system. This
repo holds only data, no code:

- [`roles/`](roles/) — one Markdown file per role, describing what that role answers/handles in a
  ticket refinement and what it explicitly does not.
- [`users.yml`](users.yml) — maps people to roles, keyed by an issue-system-agnostic identity
  (currently `github`; other systems like `jira` can be added as additional keys later without a
  schema change).

The `/frontier` skill clones/pulls this repo locally and reads it at the start of every run to
decide who needs to answer next on a given issue. It does not write back to this repo.

## Editing roles

Each role file's `code` in its frontmatter is permanent once used — it's baked into issue comment
history (e.g. `Q-ARCH-1.1`) and must never be renamed or reused for a different role.

## Editing users

Add an entry per person under `users:` in `users.yml`. A person can hold multiple roles; a role can
have multiple people.
