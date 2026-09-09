# Features

What OpenSwap does today: the CLI, macOS extra, Desktop widget, and 5-hour kickoff. OpenSwap is a standalone MIT descendant of [claude-swap](https://github.com/realiti4/claude-swap).

## Core (CLI)

| Feature | Where | Notes |
| --- | --- | --- |
| Save and switch Claude Code logins | `openswap add`, `openswap switch` | Does not log you out |
| API key or setup token slots | `openswap add-token`, extra Add | Switch-only; no 5h/7d bars. Kickoff and autoswitch skip API keys |
| 5-hour and 7-day usage | `openswap list`, extra, widget | Same numbers everywhere |
| Per-model weekly limits (Fable, …) | `openswap list`, popover, title option | Fold into auto-switch with `autoswitch.model` |
| Auto-rotate near a limit | `openswap auto`, extra Settings | Shared engine and `settings.json` policy; extra on/off in `menubar_settings.json` |
| **best** strategy | default | Stay until ~90%, then most quota left |
| **consume-first** strategy | Settings or `openswap config` | Soonest **weekly** reset (use-it-or-lose-it) |
| **soonest-5h** strategy | Settings or `openswap config` | Soonest **5-hour** session reset |
| Aliases, disable, export/import | CLI | `openswap export` / `import`. Disable keeps the login, skips rotation |
| JSON for scripts | `--json` | `auto --json` is an event stream |

Guides: [Getting started](Getting-Started) · [Accounts](Accounts) · [Auto-switch](Auto-Switch) · [CLI reference](CLI-Reference)

## macOS extra

| Feature | Where | Notes |
| --- | --- | --- |
| Usage popover | Click the extra | Bars, percent, time until reset. Stays while you look; closes ~12s after the pointer leaves |
| Click a card to switch | Popover | First click counts. Starts the auto-switch cooldown so the engine does not snap back |
| Org names on cards | Popover, title, widget | Alias or org tag (`personal`); email as subtitle |
| Auto-switch control | Top-right of the popover | Settings is a page in the box; More is overflow |
| Dark Mode | System Settings → Appearance | Popover, not the menu bar wallpaper tint |
| Compact title | Asterisk off (default) | No empty gap on the left of the extra |
| Optional `✻` | Settings → Advanced | Off by default |
| Title: name, 5h, 7d, Fable | Settings | |
| Auto-switch from the extra | Settings | Same engine as `openswap auto` |
| Strategy picker | Settings | best / consume-first / soonest-5h |
| Notifications | System | Switch, quarantine, exhausted, kickoff |
| Remember position | Cmd-drag | Position is remembered |
| Start at login | `openswap menubar --install-service` | Starts at login, not a Dock app |

Guide: [Menu bar](Menu-Bar)

## Desktop widget

| Feature | Where | Notes |
| --- | --- | --- |
| Small / medium / large / extra large | Notification Center and Desktop | Small is most remaining (not locked to active); up to 3 / 6 / 10 |
| Edit Widget | Right-click the widget | All accounts, combined remaining, or one account; 5h / 7d / both |
| Combined remaining | Widget | Remaining slots across healthy accounts, not an average percent |
| Last updated | Widget footer | When the snapshot is older than 10 minutes |
| Tap to switch | Widget | Extra must be running; same cooldown as a card click |
| Live countdown | Widget | Extra writes a snapshot the widget reads |
| Dark Mode | System appearance / wallpaper | Follows Light / Dark |
| Signed host app | `openswap widget --install` | Needs this git checkout and Xcode |

Guide: [Desktop widget](Desktop-Widget)

## 5-hour kickoff

| Feature | Where | Notes |
| --- | --- | --- |
| Open idle 5h windows on a schedule | Settings → Start 5-hour window | Local clock, once per day |
| Does not change default login | | Live login pinged in place |
| Skips API keys and open windows | | Stale yesterday rows are pinged |

The time you set is the **start**, not “9:00 minus 5 hours.” Guide: [5-hour kickoff](Five-Hour-Kickoff)

## Claude Code status line

| Feature | Where | Notes |
| --- | --- | --- |
| Account name on your existing line | `openswap statusline --install` | Opt-in. Keeps your status line; adds the OpenSwap account name on the row with the percentages |
| Uninstall | `openswap statusline --uninstall` | Restores the previous command, or removes a line we created |

Guide: [Status line](Status-Line)

## Not in this product

- Terminal dashboard (`openswap tui` / `openswap watch`): gone. Use the extra or `openswap list`.
- Session mode (`openswap run` / `map` / `unmap`): gone. Switch with the extra or `openswap list` / `openswap switch`. [Sessions](Sessions).

## Not yet

- Placing the extra next to Claude’s extra automatically (Cmd-drag it)
- Placing the widget automatically (Edit Widgets → OpenSwap)
- A `openswap kickoff` CLI command (kickoff is extra-only)
