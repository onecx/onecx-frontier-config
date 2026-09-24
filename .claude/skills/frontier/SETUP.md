# One-time local setup

Runs the first time [SKILL.md](SKILL.md) Step 2 finds neither a `.frontier.yml` in the target repo
nor a `~/.config/frontier/config.yml` on this machine.

1. Ask for the config repo URL (default/suggestion: `https://github.com/onecx/onecx-frontier-config`).
2. Write it to `~/.config/frontier/config.yml`:
   ```yaml
   config_repo: https://github.com/onecx/onecx-frontier-config
   default_repo: ""
   ```
3. Clone it to the local cache, keyed by a slug derived from the URL (e.g. the
   `owner-repo` portion) so multiple config repos can be cached side by side:
   ```
   mkdir -p ~/.cache/frontier
   git clone <config_repo> ~/.cache/frontier/<config-repo-slug>
   ```

Mention, once, that if this target repo will use frontier regularly, committing a `.frontier.yml`
there (see Step 2 of [SKILL.md](SKILL.md)) means teammates skip this bootstrap entirely — but do
this as a suggestion, not an automatic action; don't create or commit that file without being
asked.

Return to [SKILL.md](SKILL.md) Step 3 once this is done. `default_repo` starts empty; Step 1 of
the main flow fills it in the first time it's actually needed and asked for.
