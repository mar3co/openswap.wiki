# Reset events

Quota you don't use before a window resets is gone. OpenSwap can tell you, or your own automations, when an account's usage window starts, is about to end with quota left, or resets, so you can put that quota to work.

## Events

| Event | When |
| --- | --- |
| `window.started` | A new 5-hour window is running. OpenSwap sees it at its next usage check, so it can be a few minutes late |
| `window.ending_soon` | The window ends soon and enough quota is left (30 minutes before a 5-hour reset, 3 hours before a weekly one, with at least 20% left, by default) |
| `window.reset` | The window ended and its quota is fresh. For the weekly window this is also the start of the next week |

Events are per account, for Claude Code and Codex accounts. Each one fires once, even after OpenSwap restarts. Events only fire while the menu bar extra is running; a reset that passed while the Mac was asleep fires when it wakes.

## Notify on this Mac

Settings → **Automation** → **Reset events** → **Notify on this Mac**. Off by default. You get banners like “Work: weekly ends in 2h 59m” with “39% left”.

## Webhooks

Send events to your own automations (ntfy, Zapier, n8n, a script on this Mac):

```bash
openswap events add-webhook https://example.com/hook
```

OpenSwap prints a signing secret once. Copy it now; it is kept in your Keychain and not shown again. The URL must be `https://`; plain `http://` works only for `localhost`, `127.0.0.1` or `::1`.

Each event is a JSON `POST`:

```json
{
  "id": "evt_3f1c9a0b7d2e4f6a8b1c2d3e",
  "type": "window.ending_soon",
  "provider": "claude",
  "account": { "label": "Work", "email": "a@example.com", "org": "Acme" },
  "window": "seven_day",
  "resets_at": "2026-11-09T17:00:00Z",
  "seconds_until_reset": 7200,
  "used_pct": 61.0,
  "remaining_pct": 39.0,
  "is_active_account": false,
  "scoped_limits": [ { "name": "Fable", "used_pct": 100.0, "resets_at": "2026-11-10T09:00:00Z" } ],
  "measured_at": "2026-11-09T14:58:40Z",
  "observed_at": "2026-11-09T15:00:00Z",
  "mac": "Yohan's MacBook Pro"
}
```

- `id` is the same on every Mac for the same moment, so drop repeats by `id` (two Macs with the same accounts each send it).
- `measured_at` is when the usage numbers were fetched; OpenSwap never makes an extra usage request just for an event.
- No tokens, passwords or session content are ever sent.

### Check the signature

Every request has an `OpenSwap-Signature: t=<unix time>,v1=<hex>` header, an HMAC-SHA256 of `<t>.<raw body>` keyed with your secret. Check it on the raw body before parsing, and reject old timestamps:

```python
import hashlib, hmac, time

def verify(secret: str, header: str, body: bytes) -> bool:
    parts = dict(p.partition("=")[::2] for p in header.split(","))
    t, sig = parts.get("t", ""), parts.get("v1", "")
    if not t.isdigit() or abs(time.time() - int(t)) > 300:
        return False
    expected = hmac.new(secret.encode(), f"{t}.".encode() + body, hashlib.sha256).hexdigest()
    return hmac.compare_digest(expected, sig)
```

### Delivery

OpenSwap tries three times (now, after 30 seconds, after another minute), then gives up. A redirect or a 4xx answer (other than 408 and 429) is not retried. Use the final URL rather than one that redirects. OpenSwap never re-sends an event after it quits or restarts, so an event cut off mid-delivery can be lost. A retry after a timeout or server error can still deliver an event twice, so always drop repeats by `id`. `openswap events list` shows the last error and the last failure for each webhook, and Settings says when a delivery failed.

## Choose what each destination gets

The Mac notification and every webhook have their own filter:

```bash
openswap events                                   # list destinations and filters
openswap events add-webhook URL --windows seven_day --events ending_soon --min-left 30
openswap events set wh_1a2b3c4d --lead-5h 45      # change a filter
openswap events set mac --events reset --enable   # the Mac notification, too
openswap events set wh_1a2b3c4d --disable         # pause a webhook
openswap events test wh_1a2b3c4d                  # send a sample event ("test": true)
openswap events remove wh_1a2b3c4d                # delete a webhook and its secret
```

| Flag | Default | Notes |
| --- | --- | --- |
| `--accounts` | all | Comma-separated `provider:email:org_uuid` keys, for example `claude:a@example.com:<org uuid>`. A key that matches no account prints a warning that lists your accounts' keys |
| `--windows` | both | `five_hour`, `seven_day` |
| `--events` | all three | `started`, `ending_soon`, `reset` |
| `--lead-5h`, `--lead-weekly` | 30, 180 | Minutes before the reset to send `ending_soon` |
| `--min-left` | 20 | Send `ending_soon` only with at least this percent left |

Pair it with [5-hour kickoff](Five-Hour-Kickoff): kickoff opens the window on a schedule, and `window.started` tells your automation it is open.
