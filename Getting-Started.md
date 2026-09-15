# Getting started

## Requirements

- macOS (OpenSwap ships the extra, widget, and kickoff here)
- [Claude Code](https://docs.anthropic.com/en/docs/claude-code) installed and logged in
- For the widget: Xcode plus an Apple Development signing identity

## Install

One command:

```bash
curl -fsSL https://raw.githubusercontent.com/mar3co/openswap/main/install.sh | bash
```

It installs [uv](https://docs.astral.sh/uv/) if you do not have it (uv brings its own Python), clones OpenSwap to `~/.openswap`, installs the `openswap` command, saves the Claude account you are logged into, and starts the menu bar extra now and at every login. OpenSwap is not on PyPI.

On a brand-new Mac, macOS first asks to install its Command Line Tools. Let that finish, then run the command again.

Already have a clone? `OPENSWAP_DIR=/path/to/openswap bash install.sh` installs from it. The install is editable, so `openswap` stays pointed at the checkout and `openswap widget --install` can find `macos/OpenSwapWidget`.

### Upgrade

Run the install command again, or:

```bash
openswap upgrade
```

Either one pulls the checkout, reinstalls the tool, and refreshes the extra and widget if you installed them. If you moved the clone, reinstall from the new path.

## Save your accounts

The installer already saved the account you were logged into. For each additional account:

1. Log into Claude Code with the next account. Do **not** run `/logout` first: current Claude Code may revoke the refresh token you still need.
2. Run `openswap add`.
3. Repeat for each account.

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

You usually do not need to restart Claude Code. macOS Keychain is cached for about 30 seconds; restart Claude Code (or the VS Code extension tab) only if you want the new account instantly.

## Auto-rotate

```bash
openswap auto
```

When the active account’s 5-hour or 7-day window reaches 90%, OpenSwap moves you to the account with the most quota left. Turn this on from the extra instead if you prefer: Settings → Auto-switch accounts.

See [Auto-switch](Auto-Switch).

## macOS extra

The installer started it. Click it for usage bars. See [Menu bar](Menu-Bar).

If it is not there, or you want to save the current login and start it again:

```bash
openswap setup
```

## Next

- [Accounts](Accounts)
- [Desktop widget](Desktop-Widget)
- [Status line](Status-Line) (optional: account name in Claude Code)
- [Troubleshooting](Troubleshooting) if `openswap add` or a switch fails
