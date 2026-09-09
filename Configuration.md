# Configuration

Three JSON files in the OpenSwap directory. You rarely need to edit them by hand.

| File | Who uses it | What it holds |
| --- | --- | --- |
| `settings.json` | CLI and extra | Shared policy: `autoswitch.*` and CLI `ui.theme`. Edit with `openswap config` |
| `menubar_settings.json` | Extra only | Title, refresh, auto on/off, kickoff, asterisk. Edit in popover Settings |
| `autoswitch_state.json` | Engine | Cooldown, last switch, quarantines. Delete this file to reset |

On macOS: `~/Library/Application Support/OpenSwap/` (first run moves `~/.claude-swap-backup` here). Credentials are in Keychain, not that folder. Widget layout is per-widget in Edit Widget, not these files.

```bash
openswap config                 # effective values (`(default)` = not set)
openswap config get autoswitch.threshold
openswap config set autoswitch.threshold 80
openswap config set autoswitch.strategy consume-first
openswap config unset autoswitch.threshold
openswap config path
openswap config --help          # every key, range, default
```

Flags on `openswap auto` override `settings.json` for that process. `openswap config` does not edit extra display or kickoff.

## `autoswitch.*`

| Key | Default | Notes |
| --- | --- | --- |
| `autoswitch.threshold` | 90 | Percent on the closer 5-hour or 7-day window that starts a look for a better account |
| `autoswitch.strategy` | `best` | `best`, `consume-first` (soonest weekly reset), or `soonest-5h` (soonest 5-hour reset) |
| `autoswitch.intervalSeconds` | 60 | CLI `openswap auto` poll interval |
| `autoswitch.cooldownSeconds` | 300 | Minimum gap between proactive switches (a card click in the extra starts this clock too) |
| `autoswitch.hysteresisPct` | 10 | Target must beat the active account by this many percent |
| `autoswitch.model` | (unset) | `Fable`, `Fable,Opus`, or `all` |
| `autoswitch.includeApiKeyAccounts` | false | Allow rotating onto `sk-ant-api…` slots |
| `autoswitch.unhealthyTicks` | 3 | Consecutive failed polls before unhealthy |

See [Auto-switch](Auto-Switch).

## `ui.theme`

`dark`, `light`, or `auto` (follow the terminal). This is the CLI color theme, not the extra’s Dark Mode (the extra follows System Settings → Appearance).

```bash
openswap config set ui.theme dark
```

## Extra display (`menubar_settings.json`)

Changed from Settings in the popover (and Advanced):

- Account name in the title
- Title percentages (`off` / 5h / 7d / both)
- Model limits in the title
- Refresh interval (30s / 60s / 5 min)
- Auto-switch on/off (policy still comes from `settings.json`)
- 5-hour kickoff on/off and time
- Optional `✻` in the title (off by default)

## Other files in that directory

| File | Role |
| --- | --- |
| `sequence.json` | Slot order |
| `openswap.log` | Switch history (More → Switch history) |
| `sessions/` | Isolated profiles for idle-slot 5-hour kickoff |
| `widget-snapshot.json` | Extra → Desktop widget |

Credentials live in the macOS Keychain, not in that folder.
