# Status line (optional)

OpenSwap can add the current account name to your [Claude Code status line](https://code.claude.com/docs/en/statusline). Off by default.

If you already have a status line, OpenSwap keeps it and puts the account name on the same row as the percentages (alias, or org name, or `personal`). If you do not have one, install prints just the account name.

Switching still happens in the extra or with `openswap switch`. The status line is glance only.

## Turn it on

```bash
openswap statusline --install
```

That writes `statusLine` in `~/.claude/settings.json`. It does not change your Claude login.

## Codex label

```bash
openswap statusline --codex
```

Prints the live Codex account label (from `auth.json` and the Codex roster). It does **not** wrap Codex `config.toml`; Codex TUI has no command hook.

## Turn it off

```bash
openswap statusline --uninstall
```

Restores the command you had before, or removes the status line if OpenSwap created it.

## Name does not show

- Install once, then start a new Claude Code session (or wait for the next status-line refresh)
- The live login must be a saved OpenSwap account (`openswap list`)
- Two orgs on the same email need aliases or org names so the line stays readable
