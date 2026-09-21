# Menu bar (macOS)

The extra is a small title in the macOS menu bar. Click it for a popover with usage bars. It can run the same auto-switch engine as `openswap auto`, show notifications, and fire the [5-hour kickoff](Five-Hour-Kickoff).

## Install and keep it running

```bash
openswap setup                       # save the current login, start the extra now and at every login (the installer ran this)
openswap menubar --install-service   # start at login without saving an account
openswap menubar --service-status
openswap menubar --uninstall-service
```

`openswap menubar` without `--install-service` runs in the foreground and dies with that terminal.

The login item is `~/Library/LaunchAgents/com.opensoft.openswap.menubar.plist`. Logs:

- `~/Library/Logs/com.opensoft.openswap.menubar.log`
- `~/Library/Logs/com.opensoft.openswap.menubar.err`

After `openswap upgrade` or a `git pull` on an editable install, restart it:

```bash
launchctl kickstart -k "gui/$(id -u)/com.opensoft.openswap.menubar"
```

## Popover

Click the extra. **Claude** and **ChatGPT** tabs filter the cards. Each card shows 5-hour, 7-day, and per-model (Fable, …) rows: bar, percent, time until reset. The title is the alias, or the org name (`personal` when there is no org). The email is the subtitle, so two orgs that share an address stay distinct. ChatGPT bars are **Codex usage**, not ChatGPT message limits.

- Click a **Claude** card to switch. A real switch shows a notification and closes the popover. Clicking the account you are already on just closes it. The restart-Claude-Code sentence appears only when Claude Code (or an IDE lock) is actually running.
- Click a **ChatGPT** OAuth card for [experimental desktop switching](ChatGPT). Switching is off until Settings → **Automation** → **Enable ChatGPT switching**. A click while it is off offers **Enable in Settings**. When it is on, confirm **Switch and open ChatGPT** or **Restart ChatGPT**. That does not prove which profile ChatGPT loaded.
- If a Claude card says **Signed out**, that account’s token is dead. Last-known usage bars may still show. Clicking it does not switch the dead backup. If Claude Code is already that account (same email and org), the extra captures the new login. If Claude Code is signed in as someone else, it asks before opening login, because that signs the current account out. If nothing is signed in, it opens `claude auth login` in Terminal with that email filled in. After you finish login, click the card again, or wait: the extra captures a matching login on its own.
- **Auto-switch** is the switch in the top-right. On Claude it runs live rotation. On ChatGPT it only **suggests** a replacement ([Review switch](ChatGPT)); you still confirm before ChatGPT restarts. Consume-first / soonest-5h show a one-line hold reason under the header (why it is staying, or which account it would pick).
- Rotate and Best stay on the Claude tab. **Settings** opens a page in the same box. **More** is overflow only (Add, rename, disable, remove, history, quit). Neither dismisses the popover.
- Clicking a Claude card asks **Switch to X?** before it swaps the live login (turn that off in Settings if you prefer one click).
- **More → Rename account** gives a slot a short name; that name shows in the title when **Show account name** is on and works anywhere a number or email does. Leave it blank to remove the name.
- **More → Add account** can capture the current Claude login, take an API key / setup token, or **Sign in with ChatGPT**. API-key cards show **API key (no quota)** instead of usage bars.
- The popover stays while you are looking at it (pointer on the extra or the box). After the pointer leaves, it closes in about 12 seconds. A click outside closes it immediately.

If Auto-switch is on, picking a Claude card starts the usual 5-minute cooldown so the engine does not immediately switch you back (especially on consume-first). An account that is actually at its limit can still be moved off. See [Auto-switch](Auto-Switch).

The popover follows **System Settings → Appearance** (Light, Dark, or Auto). It does not follow the menu bar’s wallpaper tint.

## Title

Settings → **General** → Menu bar:

| Setting | Default | Effect |
| --- | --- | --- |
| Show | Claude | **Claude**, **ChatGPT**, **Both**, or **Logo only**. Independent of the open popover tab. |
| Show account name in menu bar | on | Alias, org name, or email local-part |
| Show 5-hour % in menu bar | on | Session window percent. Off = no 5h figure. |
| Show 7-day % in menu bar | on | Weekly window percent. Off = no 7d figure. |
| Show model limits in title | off | e.g. `Fable 10%`. Only shown when Claude is included. |
| Confirm before switching | on | Ask before a Claude card click swaps the live login |
| Refresh interval | 60s (service often 5 min) | How often usage is fetched |

The OpenSoft mark is always in the extra. **Logo only** hides the account text without clearing those preferences. There is no asterisk setting.

## Auto-switch from the extra

Settings → **Automation**:

- **Auto-switch Claude accounts**: run the Claude engine in the extra (no extra `openswap auto` terminal).
- **Enable ChatGPT switching**: allow experimental ChatGPT desktop restarts (off by default). See [ChatGPT](ChatGPT).
- **Suggest ChatGPT account switches**: pick a replacement from Codex quota; you still confirm every restart. Disabled until switching is on. Cannot run with live Codex CLI rotation.
- **Auto-switch Codex CLI accounts**: `autoswitch.codexEnabled` (default on). Shown when Claude auto-switch is on.
- **Switch at** and **Choose the next account by**: shared policy, only while Claude auto-switch or ChatGPT suggestions are on. Threshold is 80 / 90 / 95 / 98%. Strategy is Most quota left (`best`), Burn weekly first (`consume-first`), or Burn 5-hour first (`soonest-5h`).
- **Start available 5-hour windows**: [kickoff](Five-Hour-Kickoff). Only accounts that report a 5-hour limit are pinged.

Policy lives in `settings.json` (`openswap config`) and is shared with the CLI. The on/off toggles, title, and kickoff live in `menubar_settings.json` (popover Settings). See [Auto-switch](Auto-Switch) and [Configuration](Configuration).

## Notifications

Switches, quarantines, all-accounts-exhausted, and kickoff results show as macOS notifications. Clicking the extra still opens the popover, not a menu. After an experimental ChatGPT restart, a silent **ChatGPT reopened** notification asks you to check the profile.

## Place it next to Claude’s extra

macOS has no API to pin an extra next to another app. Cmd-drag the extra where you want it. The position is remembered.

## Dark Mode

The popover and the widget follow System Settings → Appearance. If the extra looks light while the rest of the Mac is Dark, restart it (`launchctl kickstart` above) so it picks up the change.
