# Loreo plugin

Bring your authorized [Loreo](https://getloreo.com) meeting memory into ChatGPT, Codex, Claude, and other MCP-compatible assistants.

Loreo can search transcripts by meaning, retrieve meeting notes and action items, find prior conversations with a person, export meeting text, and answer questions with timestamped citations. The connector is read-only.

## Requirements

- A Loreo Pro or Team account
- AI Agent Access enabled in Loreo Account settings
- An assistant that supports remote MCP with OAuth

## Connection

The plugin uses Loreo's production Streamable HTTP MCP server:

```text
https://api.getloreo.com/mcp
```

When prompted, sign in to Loreo and approve the AI Agent Access disclosure. No API key is required for OAuth-capable clients.

## Privacy and control

- Agent access is off until the Loreo account owner allows it.
- The connector cannot edit, delete, share, email, or publish meetings.
- Individual meetings can be excluded from agent access.
- Encrypted meetings are never exposed to connected assistants.
- Account, attendee, and workspace permissions apply to every call.
- Every allowed and denied tool call is audited by Loreo.

See the [connector guide](https://getloreo.com/ai-connectors), [Privacy Policy](https://getloreo.com/privacy), and [Terms of Service](https://getloreo.com/terms).

## Tools

- `list_recent_meetings`
- `search_meetings`
- `get_meeting`
- `get_action_items`
- `find_person`
- `export_meeting`
- `ask`

## Support

Visit [Loreo Support](https://getloreo.com/support) or email support@getloreo.com.

## License

MIT
