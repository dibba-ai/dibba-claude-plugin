# Dibba.ai for Claude

Connect [Dibba.ai](https://dibba.ai), the AI budget tracker, to Claude. Ask
about your spending in plain language, compare periods, check your savings
goals and spending limits, and record or fix transactions without opening the
app. Dibba tracks your money; it never transfers money or makes purchases.

## What you can do

- **Search transactions** by merchant, category, amount or date.
- **See spending summaries** for a day, week, month or year, compared with
  the period before.
- **Track savings goals and spending limits**: progress, create, edit or
  archive goals, set a limit.
- **Record income and expenses**, correct a saved transaction, or delete one.
- **Check notification settings and your plan** (free or Premium).

Try:

- "How much did I spend this week compared with last week?"
- "Show my five latest transactions."
- "Add 18 AED for lunch today."
- "How close am I to my savings goal?"

## Setup

1. Install the plugin from the Claude directory.
2. Open the plugin's **Connectors** tab and connect **Dibba.ai**, or add
   `https://api.dibba.ai/mcp` as a custom connector.
3. Sign in with the account you use in the Dibba app.

In Claude Code you can also install it straight from this repository:

```
/plugin install dibba-ai --marketplace dibba-ai/dibba-claude-plugin
```

### Other MCP clients

Cursor, VS Code, ChatGPT and any client that supports remote MCP servers with
OAuth can connect to the same server over Streamable HTTP:

```json
{
  "mcpServers": {
    "dibba-ai": {
      "url": "https://api.dibba.ai/mcp"
    }
  }
}
```

You need a Dibba account. Create one in the Dibba app first.

## Free plan and Premium

On the free plan, Claude sees the last 7 days of transactions, daily and
weekly summaries, and one active savings goal. Premium, bought in the Dibba
iOS app, unlocks full history, monthly and yearly summaries, and more goals.

## What's inside

- `.mcp.json`: the Dibba MCP server, `https://api.dibba.ai/mcp`
  (OAuth sign-in, 13 tools).
- `server.json`: the entry for the official MCP Registry.
- `skills/dibba`: how Claude should use the tools. It looks data up before
  answering and confirms before it edits or deletes anything.

## Privacy and support

- Privacy policy: https://dibba.ai/privacy
- Terms: https://dibba.ai/terms
- Support: support@dibba.ai
