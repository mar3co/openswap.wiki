# Getting started

## Requirements

- Python 3.12 or newer
- [Claude Code](https://docs.anthropic.com/en/docs/claude-code) installed and logged in
- macOS extras: the `menubar` extra (`rumps`), and for the widget Xcode plus an Apple Development signing identity

## Install

### From git (macOS)

The menu bar extra, Desktop widget, and 5-hour kickoff live in this checkout. OpenSwap is not on PyPI.

```bash
git clone https://github.com/mar3co/openswap.git
cd openswap
uv tool install --editable '.[menubar]'
```

An editable install keeps `openswap` pointed at the clone, so `openswap widget --install` can find `macos/OpenSwapWidget`.

### Upgrade

```bash
git pull
uv tool install --editable '.[menubar]'
```

`openswap upgrade` refuses PyPI.

After an upgrade, restart the extra so it loads the new code:

```bash
launchctl kickstart -k "gui/$(id -u)/com.opensoft.openswap.menubar"
```

## Save your accounts

1. Log into Claude Code with the first account.
2. Run `openswap add`.
3. Log into Claude Code with the next account. Do **not** run `/logout` first: current Claude Code may revoke the refresh token you still need.
4. Run `openswap add` again.
5. Repeat for each account.

Give a slot a short name if you want:

```bash
openswap add --alias work
openswap alias 2 personal
```

Check what you have:

```bash
openswap list
openswap status
```

`openswap list` is the dashboard: 5-hour and 7-day usage and reset times for every slot.

## Switch

```bash
openswap switch                 # next account
openswap switch 2               # slot number
openswap switch user@example.com
openswap switch work            # alias
openswap switch --strategy best # most quota left
```

You usually do not need to restart Claude Code. On Linux and Windows the next message picks up the new login. On macOS, Keychain is cached for about 30 seconds; restart Claude Code (or the VS Code extension tab) only if you want it instantly.

## Auto-rotate

```bash
openswap auto
```

When the active account’s 5-hour or 7-day window reaches 90%, openswap moves you to the account with the most quota left. Turn this on from the extra instead if you prefer: More → Settings → Auto-switch accounts.

See [Auto-switch](Auto-Switch).

## macOS extra

```bash
openswap menubar --install-service
```

That starts the extra now and at every login. Click it for usage bars. See [Menu bar](Menu-Bar).

## Next

- [Accounts](Accounts)
- [Sessions](Sessions) if you want two accounts working at once
- [Desktop widget](Desktop-Widget)
- [Troubleshooting](Troubleshooting) if `openswap add` or a switch fails
