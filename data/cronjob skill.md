# How to Set Up a Working Cron Job That Delivers via Telegram in OpenClaw

This guide covers how to create cron jobs that send messages directly to a Telegram user — reliably and without the agent replying in the wrong session.

---

## Prerequisites

- OpenClaw gateway running (`openclaw gateway status`)
- Telegram channel connected (`openclaw channels list`)
- Know your Telegram chat ID (numeric, e.g. `7803638565`)

---

## The Pattern That Works

Use a `systemEvent` cron job that fires `openclaw agent` with `--deliver` to push the message to Telegram.

### Step 1: Find your Telegram Chat ID

Send any message to your bot on Telegram first to open a session, then run:

```bash
openclaw channels list
```

---

## Method 1: Using the Cron Tool (Recommended)

```json
{
  "schedule": { "kind": "every", "everyMs": 3600000 },
  "payload": {
    "kind": "systemEvent",
    "text": "Send this message to Telegram chat 7803638565: 'Your message here'"
  },
  "sessionTarget": "main"
}
```

---

## Method 2: CLI Direct

```bash
openclaw agent \
  --channel telegram \
  --to <CHAT_ID> \
  --message "Your message here" \
  --deliver
```

---

## Schedule Types

- `every` → `{"kind":"every","everyMs":3600000}` — Every 1 hour
- `cron` → `{"kind":"cron","expr":"0 9 * * *","tz":"Africa/Lagos"}` — Daily at 9 AM
- `at` → `{"kind":"at","at":"2026-03-29T08:00:00Z"}` — One-shot at specific time

---

## Examples

### Drink water reminder every 2 hours
```json
{
  "schedule": { "kind": "every", "everyMs": 7200000 },
  "payload": {
    "kind": "systemEvent",
    "text": "Send a drink water reminder to Telegram chat 7803638565: Hey! Time to drink water! 💧"
  },
  "sessionTarget": "main"
}
```

### Daily motivational quote at 8 AM
```json
{
  "schedule": { "kind": "cron", "expr": "0 8 * * *", "tz": "Africa/Lagos" },
  "payload": {
    "kind": "systemEvent",
    "text": "Send a fresh motivational quote to Telegram chat 7803638565. Pick something punchy and real."
  },
  "sessionTarget": "main"
}
```

---

## Key Rules

1. **Always use `sessionTarget: "main"`** for `systemEvent` payloads
2. **Always include the chat ID in the event text** — the agent needs it to route correctly
3. **The delivery command is:** `openclaw agent --channel telegram --to <id> --message '...' --deliver`
4. **Don't use `agentTurn` payloads** for Telegram delivery — those run in isolated sessions
5. **Telegram must have an active session** — user must have sent at least one message to the bot first

---

## Troubleshooting

| Issue | Fix |
|-------|-----|
| Message not arriving | Check `openclaw channels list` — Telegram must show `configured, enabled` |
| Gateway not running | Run `openclaw gateway start` |
| Wrong chat ID | Send a message to the bot, then check session list |
| `--to` flag error | Use numeric chat ID only, no `+` prefix |

---
*Tested on OpenClaw 2026.3.24 — macOS arm64*