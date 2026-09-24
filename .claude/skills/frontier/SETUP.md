# One-time local setup

Runs when [SKILL.md](SKILL.md) Step 2 finds neither a `.frontier.yml` in the target repo nor a
`~/.config/frontier/config.yml` on this machine.

1. Ask for the config repo URL (suggest `https://github.com/onecx/onecx-frontier-config`).
2. Write `~/.config/frontier/config.yml`:
   ```yaml
   config_repo: https://github.com/onecx/onecx-frontier-config
   default_repo: ""
   ```
3. Mention once that committing a `.frontier.yml` to the target repo lets teammates skip this
   step — as a suggestion; that file is created only when the user asks for it.

Return to [SKILL.md](SKILL.md) Step 2, which clones the cache.
