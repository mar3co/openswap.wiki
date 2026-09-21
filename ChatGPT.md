# ChatGPT (experimental)

The extra’s **ChatGPT** tab lists the same accounts as Codex CLI. Usage bars are **Codex usage**, not ChatGPT message limits. Switching the ChatGPT app is experimental: OpenSwap quits ChatGPT, swaps the shared login, and relaunches it. You must check Chat, Work, and Codex yourself. Unattended desktop rotation is not implemented.

## Switch

Click an OAuth account on the ChatGPT tab. Confirm that work is idle and that ChatGPT may quit and relaunch. API-key cards are CLI-only and cannot start a desktop switch.

Only the exact allowlisted ChatGPT.app build is supported. An unsupported version is refused. After ChatGPT reopens, check its profile menu and start a new Chat, Work, and Codex task. OpenSwap does not verify which account the app actually loaded.

## Suggest a switch

Settings → **Automation** → **Suggest ChatGPT account switches** (also the ChatGPT tab Auto-switch). Default off. It picks a replacement from Codex quota, then **Review switch** — you still confirm before ChatGPT restarts.

That mode cannot run with live Codex CLI rotation. Turn suggestions off to auto-rotate Codex CLI.

## Add an account

**ChatGPT → Add account**, or **Sign in with ChatGPT** on an empty tab. Sign in through your browser, review the account, then **Save account**. That session is separate: it does not log out or replace your current login. **Copy link** uses another browser profile; **Use a code** is device sign-in where enabled. **Save current login** captures an existing Codex login.

New accounts are enabled when saved. They can be suggested for a confirmed ChatGPT restart, or used by Codex CLI auto-switch — not both at once.

## CLI

```bash
openswap codex desktop status 2
openswap codex desktop switch 2 --confirm-restart --confirm-idle
openswap codex desktop recovery-status
openswap codex desktop recover --confirm-restart --confirm-idle
```

`switch` and `recover` refuse to run without both confirm flags. Finish all Chat, Work, and Codex work first. Developer test notes: [desktop testing](https://github.com/mar3co/openswap/blob/main/docs/chatgpt-desktop-testing.md).
