<p align="center">
  <img src="listing/logo-512.png" width="96" height="96" alt="PlugKit">
</p>

# PlugKit

Let AI agents publish, reply to messages and comments, and read analytics on
your social accounts.

PlugKit is a hosted MCP server that lets Claude, ChatGPT, Cursor and any MCP
client publish posts, answer DMs and comments, and read analytics on Instagram,
Facebook, TikTok, YouTube, X, LinkedIn, Bluesky, WhatsApp and Telegram, through
the platforms' official APIs. It is also a REST API with the same capabilities.

This repository holds the public documentation, published at
**[docs.plugkit.co](https://docs.plugkit.co)**. The server itself is a hosted
service: there is nothing to install or run.

## Connect

```
https://api.plugkit.co/mcp
```

Streamable HTTP. Sign in with OAuth (you pick read-only or full access on the
consent screen), or send an API key as `Authorization: Bearer sk_...`.

| Client | How |
| --- | --- |
| Claude | Customize → Connectors → Add → Custom connector → paste the URL |
| ChatGPT | In a browser: chatgpt.com/plugins → **+** → Add custom MCP server → paste the URL |
| Claude Code | `claude mcp add --transport http --scope user plugkit https://api.plugkit.co/mcp` |
| Cursor, VS Code | One-click install links in the [client guide](https://docs.plugkit.co/mcp/clients) |
| Gemini CLI | `gemini extensions install https://github.com/plugkitco/plugkit-docs` |
| OpenClaw, Hermes Agent | See [`skills/plugkit/SKILL.md`](skills/plugkit/SKILL.md) |

Any other client:

```json
{
  "mcpServers": {
    "plugkit": {
      "type": "http",
      "url": "https://api.plugkit.co/mcp"
    }
  }
}
```

## What an assistant can do

- Draft, schedule and publish posts with media, to one account or every account
  of a brand.
- Read the inbox and reply to direct messages; read, reply to, hide or delete
  comments and mentions.
- Set up comment-to-DM automations, follow-up sequences and broadcasts, or
  install ready-made playbooks.
- Pull analytics: per-post metrics, follower growth, top posts and the best
  times to post.
- Manage Meta and Google ad campaigns. Everything is created paused; nothing
  spends money until you activate it.

More than 100 tools and three workflows (`publish`, `inbox`, `report`):
[tool reference](https://docs.plugkit.co/mcp/tools).

## Pricing

Paid plans from $49/month, with a 7-day free trial. See
[plugkit.co/pricing.md](https://www.plugkit.co/pricing.md).

## In this repository

| Path | What |
| --- | --- |
| `*.mdx`, `docs.json` | The documentation site ([Mintlify](https://mintlify.com)). Preview with `npx mint dev`. |
| [`listing/`](listing/README.md) | Name, descriptions and logos used for directory listings |
| [`server.json`](server.json) | Entry in the official MCP Registry (`co.plugkit/mcp`) |
| [`gemini-extension.json`](gemini-extension.json) | Gemini CLI extension |
| [`skills/plugkit/`](skills/plugkit/SKILL.md) | Agent skill for OpenClaw, Hermes and other skill-based agents |

Support: contact@plugkit.co
