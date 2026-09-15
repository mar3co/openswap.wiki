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

Click the extra. Each account is a card with 5-hour, 7-day, and per-model (Fable, …) rows: bar, percent, time until reset. The title is the alias, or the org name (`personal` when there is no org). The email is the subtitle, so two orgs that share an address stay distinct.

- Click a card to switch. A real switch shows a notification and closes the popover. Clicking the account you are already on just closes it. The restart-Claude-Code sentence appears only when Claude Code (or an IDE lock) is actually running.
- If a card says **Signed out**, that account’s token is dead. Last-known usage bars may still show. Clicking it does not switch the dead backup. If Claude Code is already that account (same email and org), the extra captures the new login. If Claude Code is signed in as someone else, it asks before opening login, because that signs the current account out. If nothing is signed in, it opens `claude auth login` in Terminal with that email filled in. After you finish login, click the card again, or wait: the extra captures a matching login on its own.
- **Auto-switch** is the switch in the top-right. Consume-first / soonest-5h show a one-line hold reason under the header (why it is staying, or which account it would pick).
- Rotate and Best stay in the popover. **Settings** opens a page in the same box. **More** is overflow only (Add, rename, disable, remove, history, quit). Neither dismisses the popover.
- Clicking a card asks **Switch to X?** before it swaps the live login (turn that off in Settings if you prefer one click).
- **More → Rename account** gives a slot a short name; that name shows in the title when **Show account name** is on and works anywhere a number or email does. Leave it blank to remove the name.
- **More → Add account** can capture the current Claude login, or take an API key / setup token. API-key cards show **API key (no quota)** instead of usage bars.
- The popover stays while you are looking at it (pointer on the extra or the box). After the pointer leaves, it closes in about 12 seconds. A click outside closes it immediately.

If Auto-switch is on, picking a card starts the usual 5-minute cooldown so the engine does not immediately switch you back (especially on consume-first). An account that is actually at its limit can still be moved off. See [Auto-switch](Auto-Switch).

The popover follows **System Settings → Appearance** (Light, Dark, or Auto). It does not follow the menu bar’s wallpaper tint.

## Title

Settings (in the popover):

| Setting | Default | Effect |
| --- | --- | --- |
| Show account name in menu bar | on | Alias, org name, or email local-part |
| Show 5-hour % in menu bar | on | Session window percent. Off = no 5h figure. |
| Show 7-day % in menu bar | on | Weekly window percent. Off = no 7d figure. |
| Show model limits in title | off | e.g. `Fable 10%`. Only shown when a title % toggle is on. |
| Confirm before switching | on | Ask before a card click swaps the live login |
| Refresh interval | 60s (service often 5 min) | How often usage is fetched |

With the asterisk **off** (default), the extra shrinks to the title so you do not get a blank gap on the left. Turn the asterisk on under Settings → Advanced → Show asterisk in menu bar if you want the `✻` prefix. The `✻` also appears on its own whenever there is nothing else to show, for example when Claude Code is signed into an account you have not saved yet, so the extra never looks like it vanished.

## Auto-switch from the extra

Settings (in the popover):

- **Auto-switch accounts**: run the engine in the extra (no extra `openswap auto` terminal).
- **Auto-switch threshold** and **strategy**: only while auto-switch is on. Threshold is 80 / 90 / 95 / 98%. Strategy is Most quota left (`best`), Soonest weekly reset (`consume-first`), or Soonest 5-hour reset (`soonest-5h`).

Policy lives in `settings.json` (`openswap config`) and is shared with the CLI. The on/off toggle, title, and kickoff live in `menubar_settings.json` (popover Settings). See [Auto-switch](Auto-Switch) and [Configuration](Configuration).

## Notifications

Switches, quarantines, all-accounts-exhausted, and kickoff results show as macOS notifications. Clicking the extra still opens the popover, not a menu.

## Place it next to Claude’s extra

macOS has no API to pin an extra next to another app. Cmd-drag the extra where you want it. The position is remembered.

## Dark Mode

The popover and the widget follow System Settings → Appearance. If the extra looks light while the rest of the Mac is Dark, restart it (`launchctl kickstart` above) so it picks up the change.
