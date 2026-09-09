# Desktop widget (macOS)

A WidgetKit widget for Notification Center and the Desktop. Small: up to two accounts with the most remaining, not locked to whoever is active. Medium: up to three accounts. Large: up to six. Extra large: up to ten.

Python cannot host WidgetKit, so openswap ships a small signed host app (`OpenSwap.app`) plus an extension. The menu bar extra writes `~/Library/Application Support/OpenSwap/widget-snapshot.json` and asks the host to reload. Tap an account on the widget to switch (the extra must be running). A signed-out card is repaired the same way as in the extra, not switched onto a dead backup. Disabled accounts are not tappable.

Right-click the widget and choose Edit Widget:

- **Layout:** all accounts, combined remaining, or one account
- **Windows:** 5-hour, 7-day, or both
- **Account:** used when layout is one account

Combined remaining is remaining 5-hour or 7-day slots across healthy accounts (20% used + 80% used is `1.0 / 2` left, not 50%). It does not average personal with Ads Online, and it does not blend 5h with 7d. Tap the combined number to switch to the account with the most remaining. If the extra has not painted in 10 minutes, the widget shows when it last updated.

## Requirements

- This git checkout (the extra looks for `macos/OpenSwapWidget`)
- Xcode (command-line tools are not enough to build the `.appex`)
- An Apple Development signing identity (Xcode → Settings → Accounts)
- The [menu bar extra](Menu-Bar) running, so numbers stay live

## Install

```bash
openswap widget --install
openswap widget --status
```

That builds with your Development Team, copies `~/Applications/OpenSwap.app`, and starts LaunchAgent `com.opensoft.openswap.widget`.

Then add it:

1. **Notification Center:** click the date in the menu bar → Edit Widgets
2. **Desktop:** right-click the desktop → Edit Widgets
3. Search for **openswap**

macOS does not let apps place a widget for you.

## Uninstall

```bash
openswap widget --uninstall
```

Removes the app and the LaunchAgent. Remove the widget from the Desktop / Notification Center the same way you added it.

## Signing team

`openswap widget --install` picks a team in this order:

1. `DEVELOPMENT_TEAM` in the environment
2. The team already on `~/Applications/OpenSwap.app` (so rebuilds do not flip bundle IDs)
3. Xcode’s last-selected team, if that team has a local cert
4. Any local Apple Development cert

If identifiers ever flip, widgets you already placed can go blank until you add them again. Prefer leaving `DEVELOPMENT_TEAM` unset after the first successful install so the installed app’s team is reused.

## Dark Mode

The widget uses dynamic colors and follows Light / Dark, including Desktop widgets sitting on a light or dark wallpaper.

## Empty or stale numbers

- Start the extra: `openswap menubar --install-service`
- Confirm the snapshot exists: `~/Library/Application Support/OpenSwap/widget-snapshot.json`
- `openswap widget --status` should show the host loaded
- Rebuild if you moved machines: `openswap widget --install`
