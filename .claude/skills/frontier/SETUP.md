# One-time local setup

Runs once per machine, the first time [SKILL.md](SKILL.md) finds no `~/.config/frontier/config.yml`.

1. Ask for the config repo URL (default/suggestion: `https://github.com/onecx/onecx-frontier-config`).
2. Write it to `~/.config/frontier/config.yml`:
   ```yaml
   config_repo: https://github.com/onecx/onecx-frontier-config
   default_repo: ""
   ```
3. Clone it to the local cache:
   ```
   mkdir -p ~/.cache/frontier
   git clone <config_repo> ~/.cache/frontier/config-repo
   ```

Return to [SKILL.md](SKILL.md) Step 2 once this is done. `default_repo` starts empty; Step 3 of
the main flow fills it in the first time it's actually needed and asked for.
