# OpenSwap user guide

How to **use** OpenSwap (`openswap`): switch Claude Code accounts, read usage, auto-rotate, and run the macOS extra and widget.

This wiki is the user guide for [OpenSwap](https://github.com/mar3co/openswap), an OpenSoft app. It is a standalone MIT descendant of [claude-swap](https://github.com/realiti4/claude-swap). It includes the CLI and TUI plus a native menu bar extra, Desktop widget, and scheduled 5-hour window kickoff.

Hacking on the code (layout, tests, widget signing) lives in [`docs/`](https://github.com/mar3co/openswap/tree/main/docs) in the repo, not here.

## Start here

| I want to… | Go to |
| --- | --- |
| See every feature | [Features](Features) |
| Install and save my first accounts | [Getting started](Getting-Started) |
| Switch, alias, disable, or remove accounts | [Accounts](Accounts) |
| Rotate before I hit a rate limit | [Auto-switch](Auto-Switch) |
| Run two accounts at the same time | [Sessions](Sessions) |
| Use the macOS extra | [Menu bar](Menu-Bar) |
| Put usage on the Desktop | [Desktop widget](Desktop-Widget) |
| Open idle 5-hour windows on a schedule | [5-hour kickoff](Five-Hour-Kickoff) |
| Change threshold, strategy, theme | [Configuration](Configuration) |
| Move accounts between machines | [Backup](Backup) |
| Fix a stuck extra, token, or widget | [Troubleshooting](Troubleshooting) |
| Look up a command | [CLI reference](CLI-Reference) |

## How the pieces fit

```
Claude Code  ←  default login (~/.claude)
                 │
                 ├── openswap switch / auto     change the default login
                 ├── openswap run N             this terminal only (session)
                 ├── menu bar extra          popover + notifications + auto
                 └── Desktop widget          reads a snapshot the extra writes
```

Usage numbers come from Anthropic’s 5-hour session window and 7-day weekly window (plus per-model weekly limits such as Fable, when present). Auto-switch and the extra share the same `autoswitch.*` settings.

## Install (short)

```bash
git clone https://github.com/mar3co/openswap.git
cd openswap
uv tool install --editable '.[menubar]'
openswap add
```

Details, including Linux/Windows and upgrades, are in [Getting started](Getting-Started).
