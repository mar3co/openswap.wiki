# Accounts

Claude and Codex are **separate** rosters. Each saved login is a **slot** (`Account-1`, `Account-2`, …, or `codex:1` in the extra). OpenSwap swaps only that account’s login. Machine-wide MCP / plugin OAuth stays put.

The extra’s **ChatGPT** tab shows the Codex roster. ChatGPT bars are Codex usage. [ChatGPT](ChatGPT).

## Add (Claude)

```bash
openswap add                     # current Claude Code login
openswap add --slot 3            # prompts before overwrite
openswap add --alias work
```

If a token has expired, the extra card says **Signed out**. Click that card: it opens Claude login when needed, and only captures when the live login is that same account (email and org). Or log in with Claude Code yourself, then **More → Refresh current credentials** / `openswap add`. That updates the stored credentials instead of creating a duplicate.

### From an API key or setup token

Paste a managed API key (`sk-ant-api…`) or an OAuth setup token (`sk-ant-oat01-…`). Extra: **More → Add account → From API key or setup token…**. CLI:

```bash
openswap add-token sk-ant-api03-...          # API key (switch only, no usage bars)
openswap add-token sk-ant-oat01-...          # OAuth setup-token
openswap add-token sk-ant-api03-... --slot 3
openswap add-token - --slot 3                # stdin
openswap add-token --email you@example.com   # optional label
```

API-key slots have no 5h/7d quota. Kickoff skips them. Auto-switch skips them unless you set `autoswitch.includeApiKeyAccounts`. Combined remaining on the widget omits them.

## Add (Codex / ChatGPT)

```bash
openswap codex add
openswap codex add --alias work
```

Or **ChatGPT → Add account** / **Sign in with ChatGPT** (browser, does not log out your current login), or **Save current login**.

## List and status

```bash
openswap list
openswap list --token-status
openswap list --json
openswap status
openswap codex list
```

Rows can show `(disabled)`, `(ahead)` (weekly spend faster than even pace), and an age such as `· 6m ago` when the next usage fetch has not run yet.

## Switch

```bash
openswap switch
openswap switch 2
openswap switch user@example.com
openswap switch work
openswap switch --strategy best
openswap switch --strategy next-available   # skip accounts that are rate-limited
openswap codex switch 2
```

Disabled accounts are skipped by rotate / `best` / `next-available`, but `openswap switch 2` still works if you name the slot. ChatGPT app restarts are a separate, confirmed path: [ChatGPT](ChatGPT).

## Alias, disable, move, remove

```bash
openswap alias 2 work
openswap alias 2 --unset
openswap alias

openswap disable 2              # keep the login, leave it out of rotation
openswap enable 2

openswap move 2 1               # reassign slots (swaps if the target is taken)
openswap swap 1 2

openswap remove 2

openswap codex alias 2 work
openswap codex disable 2
openswap codex enable 2
openswap codex move 2 1
openswap codex swap 1 2
openswap codex remove 2
```

Disable is for a work account you do not want auto-switch to touch, or one you are resting. The extra and `openswap disable` / `openswap enable` toggle the same state.

## Two orgs, same email

Claude Code can have two organizations on the same user. OpenSwap tells them apart by organization, not by email. Give each slot an alias (`personal`, `adsonline`) so the extra and `openswap list` stay readable.

A warning that two slots “hold the same credential” means the **stored credential fingerprint** matches (one slot’s backup was overwritten). Same email with different orgs is expected and is not that warning.

## Unclaimed credentials

Sometimes a Claude swap leaves a stashed credential that no longer belongs to a slot. Codex has no unclaimed stash.

```bash
openswap unclaimed
openswap unclaimed --purge ID
```

Purging deletes the bytes. Recover that login with `/login` and `openswap add`.
