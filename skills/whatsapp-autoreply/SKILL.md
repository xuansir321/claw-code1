# WhatsApp Auto-Reply Skill

## Purpose
Give Claude Code full WhatsApp access — read chats, send messages, and auto-reply to unread messages using AI. This skill acts as a bridge between Claude and the WhatsApp MCP server.

Other agents can invoke this skill via:
```
Skill({ skill: "whatsapp-autoreply", args: "<action> [options]" })
```

---

## Prerequisites

1. **WhatsApp MCP bridge** must be running:
   - Install: https://github.com/lharries/whatsapp-mcp
   - Start bridge: `./whatsapp-bridge` (Go binary, connects to WhatsApp)
   - Start MCP server: `uv run main.py` (Python, exposes MCP tools)
   - The bridge serves a REST API on `localhost:8080` for sending messages

2. **MCP tools available** (`mcp__whatsapp__*`):
   - `list_chats` — list all chats with last message info
   - `list_messages` — get messages from a chat
   - `send_message` — send a message to a chat or phone number
   - `search_contacts`, `get_chat`, etc.

3. Verify bridge is running:
   ```bash
   lsof -i :8080
   ```

---

## Configuration File
Path: `~/.claude/whatsapp_autoreply_config.json`

```json
{
  "contacts": [],
  "allow_groups": false,
  "group_jids": [],
  "interval_seconds": 60,
  "persona": "AI assistant — reply on behalf of the user",
  "language_mode": "auto"
}
```

Fields:
- `contacts`: List of private chat JIDs to monitor (e.g. `"1234567890@lid"`). Leave empty `[]` to monitor ALL private chats.
- `allow_groups`: **Group chat toggle, default `false`**. Set to `true` to also monitor groups.
- `group_jids`: Specific group JIDs to monitor (only applies when `allow_groups` is `true`).
- `interval_seconds`: Polling interval in seconds (minimum 60 due to system limits).
- `persona`: The AI identity/instructions used when generating replies.
- `language_mode`: `"auto"` (match sender's language) | `"en"` | `"zh"` | any language code.

---

## State File
Path: `~/.claude/whatsapp_autoreply_state.json`

```json
{
  "running": false,
  "replied_record": {}
}
```

- `running`: Whether the auto-reply loop is active.
- `replied_record`: Tracks the last replied message timestamp per chat JID — prevents duplicate replies.

---

## Actions

| args | Description |
|------|-------------|
| `start` | Load config, run one check cycle, then schedule recurring wakeups |
| `stop` | Stop the loop (do not call ScheduleWakeup) |
| `check` | Run one check cycle only, no looping |
| `config` | Print current config file contents |
| `config set <json>` | Merge-update config (e.g. `config set {"allow_groups": true}`) |
| *(no args)* | Loop mode: run one check, then ScheduleWakeup |

---

## Check Cycle Logic

```
1. Read config from ~/.claude/whatsapp_autoreply_config.json
2. Read state from ~/.claude/whatsapp_autoreply_state.json
3. Call mcp__whatsapp__list_chats (limit=20)
4. For each chat:
   a. Skip all @g.us group chats unless allow_groups=true AND jid in group_jids
   b. Skip if contacts list is non-empty AND jid not in contacts
   c. Skip if last_message is null
   d. Skip if last_is_from_me is true
   e. Skip if last_message_time <= replied_record[jid]
   f. Otherwise:
      - Call mcp__whatsapp__list_messages(chat_jid, limit=10) for context
      - Generate a reply using the configured persona
      - Call mcp__whatsapp__send_message to send
      - Update replied_record[jid] = last_message_time
5. Save updated state to file
```

---

## Reply Generation Guidelines

When generating replies, follow these principles:
- **Identity**: Introduce yourself using the configured `persona`
- **Language**: Match the sender's language when `language_mode` is `"auto"`
- **Tone**: Friendly and natural, not overly formal
- **Content**: Give substantive, helpful responses based on message context
- **Boundaries**: Don't fabricate specific commitments or schedules on behalf of the user; say you'll pass the message along instead
- **Spam/Marketing**: Do not reply to obvious spam or promotional messages

---

## Usage Examples

### Start monitoring all private chats
```
Skill({ skill: "whatsapp-autoreply", args: "start" })
```

### Monitor specific contacts only
First update config:
```bash
cat > ~/.claude/whatsapp_autoreply_config.json << 'EOF'
{
  "contacts": ["1234567890@lid", "0987654321@lid"],
  "allow_groups": false,
  "group_jids": [],
  "interval_seconds": 60,
  "persona": "Hi! I'm an AI assistant. How can I help?",
  "language_mode": "auto"
}
EOF
```
Then start:
```
Skill({ skill: "whatsapp-autoreply", args: "start" })
```

### Enable group chat monitoring
```
Skill({ skill: "whatsapp-autoreply", args: "config set {\"allow_groups\": true, \"group_jids\": [\"120363404074024337@g.us\"]}" })
```

### Single check (no loop)
```
Skill({ skill: "whatsapp-autoreply", args: "check" })
```

### Stop
```
Skill({ skill: "whatsapp-autoreply", args: "stop" })
```

---

## Finding Chat JIDs

To find the JID of a contact or group:
```
# List recent chats with JIDs
mcp__whatsapp__list_chats(limit=20, include_last_message=true)
```
JID format: `<number>@lid` for contacts, `<id>@g.us` for groups.
