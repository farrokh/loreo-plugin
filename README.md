# Loreo plugin

Bring your authorized [Loreo](https://getloreo.com) meeting memory into ChatGPT, Codex, Claude, Google Antigravity, and other MCP-compatible assistants.

Loreo can search transcripts by meaning, retrieve meeting notes and action items, find prior conversations with a person, export meeting text, and answer questions with timestamped citations. The connector never modifies, deletes, shares, or publishes meeting content. Every call writes an audit record and usage counters, and `ask` also saves its conversation history in the user's Loreo account.

## Requirements

- Any paid Loreo plan (Light, Pro, or Team)
- AI Agent Access enabled in Loreo Account settings
- An assistant that supports remote MCP with OAuth

## Connection

The plugin uses Loreo's production Streamable HTTP MCP server:

```text
https://api.getloreo.com/mcp
```

When prompted, sign in to Loreo and approve the AI Agent Access disclosure. No API key is required for OAuth-capable clients.

In Google Antigravity, install the plugin from the Marketplace, or from this repository:

```bash
agy plugin install https://github.com/farrokh/loreo-plugin
```

## Privacy and control

- Agent access is off until the Loreo account owner allows it.
- The connector cannot edit, delete, share, email, or publish meetings.
- Individual meetings can be excluded from agent access.
- Encrypted meetings are never exposed to connected assistants.
- Account, attendee, and workspace permissions apply to every call.
- Every allowed and denied tool call is audited by Loreo.

See the [connector guide](https://getloreo.com/ai-connectors), [Privacy Policy](https://getloreo.com/privacy), and [Terms of Service](https://getloreo.com/terms).

## Tools

Each tool is listed with its read/write class (as defined in Meta's Muse connector guidelines, section 3.2), required scope, and side effects. No tool is a sensitive write. No tool sends, shares, publishes, purchases, or acts on anyone's behalf. Tool annotations: `readOnlyHint: false` (every call writes an audit record), `destructiveHint: false`, `openWorldHint: false`.

| Tool | Class | Scope | What it returns | Side effects |
|---|---|---|---|---|
| `list_recent_meetings` | Read | `meetings:read` | Recent meetings: id, title, date, duration, speakers, one-line summary | Audit record, usage counter |
| `search_meetings` | Read | `meetings:read` | Transcript passages matching the query by meaning, with meeting and timestamp | Audit record, usage counter |
| `get_meeting` | Read | `meetings:read` (+ `transcripts:read` for the transcript) | Notes: summary, decisions, action items, topics; optionally the timestamped transcript | Audit record, usage counter |
| `get_action_items` | Read | `meetings:read` | Action items from recent meetings | Audit record, usage counter |
| `find_person` | Read | `meetings:read` | A person the user saved as a speaker profile or who is named in their transcripts (name, role, company), with the accessible meetings they appear in | Audit record, usage counter |
| `export_meeting` | Read | `export` | One meeting as plain text: `txt`, `srt`, `vtt`, or `notes_txt` | Audit record, usage counter |
| `ask` | Write (not sensitive) | `ask` | An answer from the user's meetings with timestamped citations, plus a `session_id` for follow-ups | Saves the question and answer to the user's Ask history; metered usage record |

Also available: `loreo://meeting/{id}` resources (read) and two prompts, `summarize_my_week` and `open_action_items`.

Every result built from meeting content is wrapped as untrusted data, because anyone in a meeting can say anything.

## Status, errors, and rate limits

| Error | Meaning |
|---|---|
| `agent_access_disabled` | Agent access is not enabled for this account |
| `plan_required` | The account is on the Free plan; a paid plan is required |
| `no_consent` | Allow agent access in Loreo under Account → AI Agent Access |
| `insufficient_scope` | The connection lacks the named scope |
| `rate_limited` (HTTP 429) | Rate limit reached; the error states the retry delay |
| `ask_budget` | The monthly `ask` budget is used up until next month |

Current default limits, per connection:
- 120 requests per minute;
- 10 `ask` calls per minute;
- 200 `ask` calls per month (1,000 on Team).

Revoking the connection in Loreo (Account → API Settings → Connected AI Agents) stops access on the next call.

## Support

Visit [Loreo Support](https://getloreo.com/support) or email support@getloreo.com.

## License

MIT
