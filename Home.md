# OpenSwap user guide

How to **use** OpenSwap (`openswap`): switch Claude Code and Codex CLI accounts, read usage, auto-rotate, and run the macOS extra and widget.

This wiki is the user guide for [OpenSwap](https://github.com/mar3co/openswap), an OpenSoft app. It is a standalone MIT descendant of [claude-swap](https://github.com/realiti4/claude-swap). It includes the CLI plus a native menu bar extra, Desktop widget, and scheduled 5-hour window kickoff.

Hacking on the code (layout, tests, widget signing) lives in [`docs/`](https://github.com/mar3co/openswap/tree/main/docs) in the repo, not here.

## Start here

| I want to… | Go to |
| --- | --- |
| See every feature | [Features](Features) |
| Install and save my first accounts | [Getting started](Getting-Started) |
| Switch, alias, disable, or remove accounts | [Accounts](Accounts) |
| Rotate before I hit a rate limit | [Auto-switch](Auto-Switch) |
| Use the macOS extra | [Menu bar](Menu-Bar) |
| Switch ChatGPT desktop (experimental) | [ChatGPT](ChatGPT) |
| Put usage on the Desktop | [Desktop widget](Desktop-Widget) |
| Open idle 5-hour windows on a schedule | [5-hour kickoff](Five-Hour-Kickoff) |
| Show the account name in Claude Code | [Status line](Status-Line) |
| Change threshold, strategy, theme | [Configuration](Configuration) |
| Move accounts between machines | [Backup](Backup) |
| Fix a stuck extra, token, or widget | [Troubleshooting](Troubleshooting) |
| Look up a command | [CLI reference](CLI-Reference) |

## How the pieces fit

```
Claude Code  ←  default login (~/.claude)
                 │
                 ├── openswap switch / auto     change the default login
                 ├── menu bar extra          popover + notifications + auto
                 └── Desktop widget          reads a snapshot the extra writes

Codex CLI    ←  live auth.json (~/.codex)
                 │
                 ├── openswap codex switch / auto
                 └── extra ChatGPT tab       same accounts; usage is Codex quota
```

Claude and Codex are separate rotations: they never pool. ChatGPT desktop switching is experimental and off until you turn on **Enable ChatGPT switching**. You confirm, then ChatGPT quits and relaunches. It does not prove which profile ChatGPT loaded. [ChatGPT](ChatGPT).

Usage numbers come from each provider’s 5-hour session window and 7-day weekly window (plus per-model weekly limits such as Fable, when present). Auto-switch and the extra share the same `autoswitch.*` settings.

## Install (short)

```bash
curl -fsSL https://raw.githubusercontent.com/mar3co/openswap/main/install.sh | bash
```

That starts the extra in your menu bar. If Claude Code is logged in, it also saves that account. Details and upgrades: [Getting started](Getting-Started). OpenSwap ships for macOS.
