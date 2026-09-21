# Troubleshooting

## The extra is missing

```bash
openswap menubar --service-status
launchctl kickstart -k "gui/$(id -u)/com.opensoft.openswap.menubar"
```

If it is not installed: `openswap menubar --install-service`.

Logs: `~/Library/Logs/com.opensoft.openswap.menubar.{log,err}`.

## Extra is light while the Mac is Dark

The popover follows System Settings → Appearance, not the menu bar wallpaper tint. Restart the extra after changing appearance if it looks stuck.

## Extra shows only the OpenSoft mark

Settings → **General** → Menu bar → **Show** may be **Logo only**. Pick Claude, ChatGPT, or Both. There is no asterisk setting.

## ChatGPT card will not switch

Desktop switching is off by default. Settings → **Automation** → **Enable ChatGPT switching**, then wait for **Switch and open ChatGPT** or **Restart ChatGPT**. A click before that offers **Enable in Settings**.

**This ChatGPT build isn’t compatible with switching** means that build failed the compatibility check. **ChatGPT couldn’t be verified** means the signature check failed. API-key cards cannot switch the app. Details: [ChatGPT](ChatGPT).

## Widget is empty or missing

1. Extra must be running (`openswap menubar --service-status`).
2. `openswap widget --status` should show the app present and the host loaded.
3. Add it from Edit Widgets; search for **OpenSwap**. Nothing can place it for you.
4. Snapshot file: `~/Library/Application Support/OpenSwap/widget-snapshot.json`.
5. Rebuild: `openswap widget --install`. Needs this git checkout and Xcode.

If bundle IDs flipped (different Apple team), remove the old widget and add it again.

## `openswap add` / switch errors

- Do not `/logout` before `openswap add`.
- Expired token: log into that account in Claude Code, then `openswap add` again (or `openswap add --slot N`).
- Quarantined account: same as expired token, or `openswap import` a known-good export.
- “Same credential” warning on two slots: one backup may have overwritten the other. Same email with **different orgs** is normal; aliases help.

## Switch did not apply in Claude Code

Wait ~30 seconds on macOS (Keychain cache), or restart Claude Code / reopen the VS Code extension tab.

## Auto-switch is not picking the account that resets soon

Default strategy is **best**: stay until ~90% of the 5-hour or 7-day window that is closer to the limit. The countdown you see (2 hours on a 7d row) is ignored until then.

Use **consume-first** (soonest weekly reset):

```bash
openswap config set autoswitch.strategy consume-first
```

Or Settings → **Automation** → **Choose the next account by** → Burn weekly first. Restart the extra (or the `openswap auto` process) so it reloads settings.

See [Auto-switch](Auto-Switch).

## Kickoff did not run

- Enabled, and local time is at or after the scheduled clock
- At most once per local day
- Skips API-key accounts and accounts whose 5-hour window is still open
- Failed pings retry after 5 minutes

## Need a clean slate

```bash
openswap widget --uninstall
openswap menubar --uninstall-service
openswap purge
uv tool uninstall openswap
rm -rf ~/.openswap
```

That deletes backups and settings. Claude Code itself stays logged in.
