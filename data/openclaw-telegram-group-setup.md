# How to Add OpenClaw Bot to a Telegram Group

This guide explains how to set up your OpenClaw bot to work inside a Telegram group chat.

---

## Step-by-Step Setup

### 1. Disable Privacy Mode in BotFather

By default, Telegram bots in groups can only read messages that @mention them. To allow the bot to read all messages (needed for some workflows), you must disable Privacy Mode.

1. Open Telegram and message `@BotFather`
2. Send `/mybots`
3. Select your bot
4. Go to **Bot Settings → Group Privacy**
5. Click **Turn Off**

> ⚠️ If you want the bot to only respond to @mentions (recommended), you can leave Privacy Mode **on** and set `requireMention: true` in config instead.

---

### 2. Add the Bot to Your Group

1. Open the Telegram group
2. Go to **Group Settings → Members → Add Member**
3. Search for your bot by its username and add it
4. **Make the bot an Admin** — this ensures it can read messages and send replies reliably

---

### 3. Get the Group Chat ID

You need the group's chat ID for the config. Options:

- **@userinfobot** — Add it to the group, send a message, it replies with the chat ID, then remove it
- **Telegram Web** — Open the group at web.telegram.org, the URL contains the chat ID (negative number starting with `-`)
- **OpenClaw CLI** — `openclaw directory --channel telegram`

Group IDs always start with a **negative number** (e.g. `-1003506878134`).

---

### 4. Configure OpenClaw

Run these commands (replace the group ID with yours):

```bash
# Add group to allowlist
openclaw config set channels.telegram.groups."-1003506878134".enabled true
openclaw config set channels.telegram.groups."-1003506878134".requireMention true

# Set group policy
openclaw config set channels.telegram.groupPolicy "allowlist"  # Only listed groups
# OR
openclaw config set channels.telegram.groupPolicy "open"       # Any group the bot is in

# Restart gateway to apply
openclaw gateway restart
```

---

### 5. Full Config Reference

Here is the complete `channels.telegram` config block with all available options:

```json
{
  "channels": {
    "telegram": {
      "enabled": true,
      "botToken": "YOUR_BOT_TOKEN_HERE",
      "dmPolicy": "pairing",
      "groupPolicy": "allowlist",
      "streaming": "partial",
      "groups": {
        "*": {
          "requireMention": true
        },
        "-1003506878134": {
          "enabled": true,
          "requireMention": true
        }
      }
    }
  }
}
```

#### Config Field Explanations

| Field | Options | Description |
|-------|---------|-------------|
| `enabled` | `true / false` | Enables or disables the Telegram channel entirely |
| `botToken` | string | Your bot token from BotFather |
| `dmPolicy` | `"pairing"` / `"open"` | DMs: `pairing` = paired users only; `open` = anyone |
| `groupPolicy` | `"allowlist"` / `"open"` | `allowlist` = only listed group IDs; `open` = any group the bot is in |
| `streaming` | `true` / `"partial"` / `false` | Stream responses as they generate |
| `groups["*"]` | object | Default settings applied to ALL groups |
| `groups["-ID"].enabled` | `true / false` | Enable/disable a specific group |
| `groups["-ID"].requireMention` | `true / false` | If `true`, bot only responds when @mentioned |

---

## Quick Checklist

- [ ] Privacy Mode disabled in BotFather (or `requireMention: true` set)
- [ ] Bot added to the group
- [ ] Bot made **Admin** in the group
- [ ] Group chat ID obtained (negative number)
- [ ] Group added to `channels.telegram.groups` with `enabled: true`
- [ ] `groupPolicy` set to `"allowlist"` or `"open"`
- [ ] Gateway restarted: `openclaw gateway restart`

---

## Testing

Send a message in the group:
- If `requireMention: true` → `@YourBotName hello`
- If `requireMention: false` → just `hello`

The bot should respond within a few seconds. If not, check `openclaw status` and `openclaw logs --follow`.
