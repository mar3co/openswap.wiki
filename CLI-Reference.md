# CLI reference

```text
openswap list                       list managed accounts
openswap status                     show current account
openswap switch                     rotate to the next account
openswap switch <num|email|alias>   switch to a specific account
openswap add                        add the current account
openswap add-token [TOKEN|-]        register a setup-token or API key
openswap remove <num|email>         remove an account
openswap disable <num|email>        hold an account out of auto-rotation
openswap enable <num|email>         return a disabled account to rotation
openswap run <num|email> [-- ...]   run as an account, this terminal only
openswap run                        run the current dir's mapped account
openswap map <num|email> [path]     map a directory to an account
openswap map                        list directory mappings
openswap unmap [path]               remove a directory mapping
openswap alias <num|email> <name>   set a short alias
openswap alias <num|email> --unset  remove an alias
openswap alias                      list aliases
openswap swap <a> <b>               exchange two slots
openswap move <a> <slot>            assign an account to a slot
openswap auto                       auto-switch near rate limits
openswap config [set KEY VALUE]     show or change settings
openswap unclaimed [--purge ID]     list or drop stashed credentials
openswap export <path>              export accounts
openswap import <path>              import accounts
openswap tui                        interactive dashboard (also: bare openswap)
openswap watch                      dashboard, live watch page
openswap menubar                    macOS extra (foreground)
openswap menubar --install-service  keep the extra running via launchd
openswap widget --install           macOS Desktop / Notification Center widget
openswap upgrade                    self-upgrade
openswap purge                      remove all openswap data
openswap help
```

Aliases: `ls` = `list`, `rm` = `remove`, `update` = `upgrade`.

Original flag spellings (`openswap --switch`, `openswap --list`, …) still work.

## Useful flags

```bash
openswap switch --strategy best
openswap switch --strategy next-available
openswap list --token-status
openswap list --json
openswap add --slot 3
openswap add --alias work
openswap add-token sk-ant-oat01-... --email you@example.com
openswap run 2 -- --resume
openswap auto --once --json
openswap auto --strategy consume-first
openswap auto --model Fable
openswap config set autoswitch.threshold 80
openswap menubar --service-status
openswap widget --status
openswap widget --uninstall
```

## JSON

`list`, `status`, and `switch` take `--json` (one object on stdout; notices on stderr). `openswap auto --json` is an event stream.

```json
{
  "schemaVersion": 1,
  "activeAccountNumber": 2,
  "accounts": [
    {
      "number": 2,
      "email": "you@example.com",
      "active": true,
      "usageStatus": "ok",
      "usage": {
        "fiveHour": { "pct": 25.0, "resetsAt": "2026-06-22T23:29:59Z" },
        "sevenDay": { "pct": 16.0, "resetsAt": "2026-06-26T17:59:59Z" }
      }
    }
  ]
}
```

Handled errors: `{"schemaVersion":1,"error":{...}}` and a non-zero exit. New fields may appear; ignore ones you do not know.

Weekly windows may include pace fields (`expectedPct`, `aheadOfPace`, `projectedExhaustionAt`) once the week is about a day old. Disabled rows carry `"disabled": true`. Aliases appear as `"alias": "work"` when set.

## After a switch, do I restart?

Usually no. Linux and Windows re-read the credential file on the next message. macOS Keychain is cached ~30 seconds. Restart Claude Code only if you want the new account instantly.

You can keep the same conversation after switching. The first message on the new account may use extra usage while the conversation cache rebuilds.
