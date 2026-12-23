# PlugKit: directory listing kit

The one text every directory gets. Copy fields from here **verbatim**; do not
rewrite them per site. When the product changes, change this file first, then
the listings.

Raw files for forms that ask for a URL:
`https://raw.githubusercontent.com/plugkitco/plugkit-docs/main/listing/<file>`

## Identity

| Field | Value |
| --- | --- |
| Name | PlugKit |
| Website | https://plugkit.co (in a listing, use the tagged link of that directory: see [Website link per directory](#website-link-per-directory)) |
| Documentation | https://docs.plugkit.co |
| MCP server URL | `https://api.plugkit.co/mcp` |
| Transport | Streamable HTTP (remote, hosted; nothing to install) |
| Authentication | OAuth 2.1 (PKCE, dynamic client registration), or an API key as a Bearer header |
| OAuth scopes | `mcp:read`, `mcp:write` |
| Public repository | https://github.com/plugkitco/plugkit-docs |
| Official MCP Registry name | `co.plugkit/mcp` |
| Support | contact@plugkit.co |
| Privacy policy | https://plugkit.co/privacy |
| Terms | https://plugkit.co/terms |
| Pricing | Paid: Creator $49/month, Pro $97/month. 7-day free trial (card required). https://www.plugkit.co/pricing.md |
| License of this repo | MIT (documentation and listing files only; the server is a hosted service) |

## Website link per directory

Every listing that lets us set a website or homepage link uses a tagged link, so each directory's
visits, signups, trials and payments show up on their own (row « Annuaires » of the acquisition
page). One `utm_source` per directory, always `utm_medium=directory&utm_campaign=listing`:

`https://plugkit.co/?utm_source=<slug>&utm_medium=directory&utm_campaign=listing`

**Never tag the MCP server URL**: `https://api.plugkit.co/mcp` stays clean everywhere, it is what
clients install.

| Directory | `utm_source` | Where the link lives |
| --- | --- | --- |
| Official MCP Registry (Glama, PulseMCP and other mirrors inherit it) | `mcp-registry` | `websiteUrl` in [`/server.json`](../server.json) |
| skills.sh | `skills-sh` | `homepage` in [`/skills/plugkit/SKILL.md`](../skills/plugkit/SKILL.md) |
| ClawHub | `clawhub` | `homepage` of the published skill (published from a copy of `SKILL.md` with this slug) |
| GitHub (this repo's homepage) | `github` | Repository settings → Website |
| Glama | `glama` | If the connector page gets claimed; until then it shows the registry link |
| mcp.so | `mcpso` | « Website » line of chatmcp/mcpso#8837 |
| awesome-remote-mcp-servers | `awesome-remote` | Entry link in punkpeye/awesome-remote-mcp-servers#7100 |
| mcpservers.org | `mcpservers` | Submission form |
| grok-build.directory | `grok-build` | Plugin page |
| AlternativeTo | `alternativeto` | Official website field |
| ChatGPT apps directory | `chatgpt` | Website field of the app, at the next submission |
| Docker MCP Catalog, Cline Marketplace, Gemini CLI extensions | — | No website field (they show the server URL or this repo) |

## Logo

| File | Use |
| --- | --- |
| [`logo-1024.png`](logo-1024.png) | Square tile, 1024×1024, opaque dark background |
| [`logo-512.png`](logo-512.png) | Same, 512×512 |
| [`logo-400.png`](logo-400.png) | Same, 400×400 (Cline marketplace) |
| [`logo.svg`](logo.svg) | Mark only, transparent background |

Brand color: `#FB4D17`.

## One-liner (100 characters max)

> Let AI agents publish, reply to messages and comments, and read analytics on your social accounts.

## Short description (about 250 characters)

> PlugKit is a hosted MCP server that lets Claude, ChatGPT, Cursor and any MCP client publish posts, answer DMs and comments, and read analytics on Instagram, Facebook, TikTok, YouTube, X, LinkedIn, Bluesky, WhatsApp and Telegram. Sign in with OAuth.

## Long description

> PlugKit connects AI assistants to the social accounts you link in your PlugKit workspace, through the platforms' official APIs. Point any MCP client at `https://api.plugkit.co/mcp`, sign in with OAuth, and the assistant can act on your accounts. There is nothing to install and no local process.
>
> **Networks:** Instagram, Facebook, TikTok, YouTube, X, LinkedIn (member profiles and company Pages), Bluesky, WhatsApp and Telegram, plus Meta Ads and Google Ads ad accounts. WhatsApp carries messages, not posts; Telegram publishes to channels and groups, with no inbox.
>
> **What the assistant can do (100+ tools):**
> - Draft, schedule and publish posts with media, to one account or every account of a brand.
> - Read the inbox and reply to direct messages; read, reply to, hide or delete comments and mentions.
> - Set up comment-to-DM automations, follow-up sequences and broadcasts, or install ready-made playbooks (lead magnet, waitlist, welcome message).
> - Pull analytics: per-post metrics, follower growth, top posts and the best times to post.
> - Manage Meta and Google ad campaigns. Everything is created paused; nothing spends money until you activate it.
> - Search everything the account holds (`search` and `fetch`, the tool pair ChatGPT expects).
>
> Three built-in workflows ship as prompts: `publish`, `inbox` and `report`.
>
> **Access control:** you choose read-only (`mcp:read`) or full access (`mcp:write`) on the consent screen; write tools are not even listed in a read-only session. Revoke any assistant from the dashboard. An assistant only sees the profiles and accounts of the PlugKit user it acts for.
>
> **Requirements:** a PlugKit account (paid plans from $49/month, 7-day free trial) with at least one connected social account.

## Categories and tags

- Primary category: **Social Media**
- Secondary: Marketing, Communication, Analytics
- Tags: `social-media`, `instagram`, `facebook`, `tiktok`, `youtube`, `x`, `linkedin`, `bluesky`, `whatsapp`, `telegram`, `scheduling`, `publishing`, `inbox`, `dm`, `comments`, `analytics`, `meta-ads`, `google-ads`, `remote`, `oauth`

## Example prompts

1. Which social accounts do I have connected, and what can each one do?
2. Schedule this photo on Instagram and Facebook for tomorrow at 9am with this caption.
3. What messages did I get today, and which ones need a reply?
4. Which post performed best this month, and when should I post next?

## Client configuration

Generic (any client that reads an `mcpServers` block):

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

Claude Code:

```bash
claude mcp add --transport http --scope user plugkit https://api.plugkit.co/mcp
```

Per-client steps: https://docs.plugkit.co/mcp/clients

## Files in this repo used by directories

| File | Directory |
| --- | --- |
| [`/server.json`](../server.json) | Official MCP Registry (and everything that mirrors it) |
| [`/gemini-extension.json`](../gemini-extension.json) + [`/GEMINI.md`](../GEMINI.md) | Gemini CLI extensions gallery |
| [`/skills/plugkit/SKILL.md`](../skills/plugkit/SKILL.md) | ClawHub, skills.sh |
