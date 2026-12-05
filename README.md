# Google Analytics 4 MCP Server

[![sprites-ai/google-analytics-mcp-server MCP server](https://glama.ai/mcp/servers/sprites-ai/google-analytics-mcp-server/badges/score.svg)](https://glama.ai/mcp/servers/sprites-ai/google-analytics-mcp-server)

Connect Google Analytics 4 to Claude, ChatGPT, Cursor and any MCP client. Ask what happened to traffic or conversions and get the answer, read beside the ad accounts that drove the traffic.

![License: MIT](https://img.shields.io/badge/license-MIT-blue) ![MCP: remote](https://img.shields.io/badge/MCP-remote-6E56CF) ![Transport: streamable HTTP](https://img.shields.io/badge/transport-streamable%20HTTP-informational) ![Auth: OAuth](https://img.shields.io/badge/auth-OAuth-success) ![Hosted by Sprites](https://img.shields.io/badge/hosted%20by-Sprites-111111)

**Server URL:** `https://mcp.sprites.ai/mcp` · streamable HTTP · OAuth sign-in · 6 read tools · 14 write tools · every write approved by you

> The server is hosted by [Sprites](https://www.sprites.ai) at `https://mcp.sprites.ai/mcp`. This repository holds
> its documentation, client configs, MCP Registry metadata and a small local launcher (`bin/server.js`) for
> clients that only run local stdio servers.

## What's new

| Date | Change |
|---|---|
| 2026-12-04 | Local stdio launcher (`npx -y github:sprites-ai/google-analytics-mcp-server`) and a Claude Desktop bundle (`.mcpb`) in Releases |
| 2026-11-23 | Initial public release of connector docs and configs |

## Works with

- **Claude**: claude.ai and Claude Desktop, custom connector (renders approval cards)
- **Claude Code**: `claude mcp add`
- **ChatGPT**: developer mode app (Plus, Pro, Business, Enterprise, Edu) (renders approval cards)
- **Codex**: `codex mcp add` or `config.toml`
- **Cursor**: `mcp.json`
- **Gemini CLI**: `settings.json`
- **GitHub Copilot (VS Code)**: `.vscode/mcp.json`, agent mode
- **Google Antigravity**: `mcp_config.json`
- **Windsurf**: `mcp_config.json`
- **Lovable**: Connectors, Custom MCP
- **Grok**: grok.com/connectors, Custom
- **Cline**: Remote Servers, Streamable HTTP
- **Devin**: Customize, MCPs
- **Replit Agent**: Integrations, MCP Servers

Any other client that speaks remote MCP over streamable HTTP with OAuth should work with the same URL.

## Quick start

1. **Connect GA4 in Sprites.** Sign up at [sprites.ai](https://www.sprites.ai) and connect GA4 once in the Sprites integrations menu. Start a trial from the Sprites site.
2. **Add the server to your client** with the URL `https://mcp.sprites.ai/mcp` (one endpoint for every client and every channel).
3. **Sign in.** Your client opens the Sprites consent screen. Sign in with the account your channels are connected to and approve.
4. **Ask.** Try: "With Sprites, what happened to conversions last week and which channel caused it?"

## Run it as a local server (stdio)

Most clients take the server URL directly (see Setup by client below). For a client that only launches
local servers, run the launcher in this repository. It needs Node.js 18 or newer, bridges stdio to
`https://mcp.sprites.ai/mcp`, and opens the Sprites sign-in in your browser the first time.

```bash
npx -y github:sprites-ai/google-analytics-mcp-server
```

As a client config (Claude Desktop `claude_desktop_config.json`, Cursor `mcp.json`, Windsurf and others):

```json
{
  "mcpServers": {
    "sprites": {
      "command": "npx",
      "args": ["-y", "github:sprites-ai/google-analytics-mcp-server"]
    }
  }
}
```

**Claude Desktop bundle.** Download `google-analytics-mcp-server-1.1.0.mcpb` from the
[latest release](https://github.com/sprites-ai/google-analytics-mcp-server/releases/latest) and double-click it to install.

## Try it on Glama

The [Glama listing](https://glama.ai/mcp/servers/sprites-ai/google-analytics-mcp-server) shows every tool the server exposes and its quality score.

## Setup by client

### Gemini CLI extension

```bash
gemini extensions install https://github.com/sprites-ai/google-analytics-mcp-server
```

Installs the hosted server from this repository's `gemini-extension.json`. Run `/mcp auth sprites` inside Gemini CLI to sign in.


### Claude (claude.ai and Claude Desktop)

Works on Free (one custom connector), Pro, Max, Team and Enterprise.

1. Settings, then Customize, then Connectors. On Team and Enterprise an Owner adds it once under Organization settings, Connectors.
2. Click **+**, then **Add custom connector**. Name it `Sprites` and paste `https://mcp.sprites.ai/mcp`. Leave Advanced settings empty.
3. Click **Connect**, sign in to Sprites and approve.

Claude draws the Sprites approval card in the chat, so you can edit a budget or a headline in place and approve it.

### Claude Code

```bash
claude mcp add --transport http sprites https://mcp.sprites.ai/mcp
```

Then type `/mcp` inside Claude Code to finish the browser sign-in.

### ChatGPT

Plus, Pro, Business, Enterprise and Edu, on the web app. Not available on Free.

1. Settings, Security and login: turn on **Developer mode**. On Business and Enterprise an admin has to allow it first.
2. Settings, **Plugins** (formerly Connectors), then **+** to create an app.
3. Name `Sprites`, MCP server URL `https://mcp.sprites.ai/mcp`, Authentication **OAuth**. Tick the trust box and click Create.
4. Connect the app and sign in to Sprites.

### Cursor

`~/.cursor/mcp.json` (every project) or `.cursor/mcp.json` (one repo):

```json
{
  "mcpServers": {
    "sprites": {
      "url": "https://mcp.sprites.ai/mcp"
    }
  }
}
```

Cursor discovers the Sprites authorization server from the endpoint and opens a browser to sign in.

### Codex

```bash
codex mcp add sprites --url https://mcp.sprites.ai/mcp
codex mcp login sprites
```

Or by hand in `~/.codex/config.toml`:

```toml
[mcp_servers.sprites]
url = "https://mcp.sprites.ai/mcp"
auth = "oauth"
```

### VS Code and GitHub Copilot

`.vscode/mcp.json`. The top-level key is `servers`, not `mcpServers`, and a remote server needs `"type": "http"`:

```json
{
  "servers": {
    "sprites": {
      "type": "http",
      "url": "https://mcp.sprites.ai/mcp"
    }
  }
}
```

Run **Auth** above the entry, sign in, then switch Copilot Chat to **Agent** mode. Ask mode does not call MCP tools.

### Gemini CLI

`~/.gemini/settings.json`. Use `httpUrl`; a `url` entry is treated as SSE:

```json
{
  "mcpServers": {
    "sprites": {
      "httpUrl": "https://mcp.sprites.ai/mcp"
    }
  }
}
```

Restart the CLI; the first call opens the sign-in. Check with `gemini mcp list`.

### Other clients

| Client | How |
|---|---|
| Windsurf | `~/.codeium/windsurf/mcp_config.json` with `"serverUrl": "https://mcp.sprites.ai/mcp"` |
| Google Antigravity | `~/.gemini/config/mcp_config.json` with `"serverUrl": "https://mcp.sprites.ai/mcp"` (`url` and `httpUrl` are skipped) |
| Cline | Remote Servers tab, transport Streamable HTTP; in the file, `"type": "streamableHttp"` |
| Lovable | Connectors, Custom MCP, paste the URL |
| Grok | grok.com/connectors, New Connector, Custom (paid tiers) |
| Devin | Customize, MCPs, Add custom MCP, transport HTTP, authentication OAuth |
| Replit Agent | Integrations, MCP Servers, Add MCP server, Test & Save |

Copy-ready files for each are in [`configs/`](configs/).

## What it can read

- Sessions, users, engagement and conversions by any GA4 dimension
- Channel, source, medium and campaign attribution
- Landing pages (organic landing pages included), events and funnels
- Item-scoped ecommerce: revenue and units per product
- Property configuration and linked Google Ads accounts

## What it can change (with your approval)

- GA4 audiences, created from templates (for example "visited pricing but never purchased") or archived
- Ads personalization on a linked Google Ads account, so those audiences reach Google Ads as remarketing lists
- Nothing else in GA4: reports, events and property settings are read-only

Every change arrives as an approval with the before and after. In Claude and ChatGPT it is a card you can edit
in place. In clients without cards, Sprites returns the change written out with a gate id, and applies it only
after you confirm (`approve_change`). Nothing is applied by the model on its own.

## Permissions

- **OAuth.** You connect GA4 once inside Sprites with Google. Sprites requests `https://www.googleapis.com/auth/analytics.readonly` for reports and `https://www.googleapis.com/auth/analytics.edit` for the two writes above (audiences and ads personalization), plus `openid email profile`.
- **Older connections.** A GA4 connection made before the edit scope was added holds read access only. The first write shows a card asking you to grant edit access.
- **No Google Cloud project.** You do not create a service account or OAuth client.
- **Your AI client never holds a Google credential.** It holds a Sprites OAuth token bound to `https://mcp.sprites.ai/mcp`.

## Tools

The server exposes 20 tools to the model: 6 read tools and 14 write tools. Write tools that touch an ad account or a site only propose; nothing reaches either until you approve it. The tools that do the GA4 work:

| Tool | What it does on GA4 |
|---|---|
| `analyze` | Sessions, users, conversions and revenue for any period, with the comparison. |
| `research` | The landing pages, channels and cohorts behind a change. |
| `optimize` | GA4 audiences for remarketing, proposed as approval cards. |
| `run_task` | Anything that crosses GA4 and another channel in one job. |
| `schedule_task` | A recurring brief that arrives without anyone opening GA4. |

GA4 requests use `channel: seo_web` (the schema groups website, Search Console and GA4 there), or `all` when the question spans ad channels too.

Every task tool takes the same input: `goal` (the request written to stand on its own: Sprites sees only this
string, not the chat), `title` (a short label), `channel`, and `today` (the user's local date, so "last 30 days"
resolves correctly). Long tasks return a run id; `task_status` collects the result and `cancel_task` stops it.

<details>
<summary>Full tool list (20 tools, plus <code>approve_change</code> on clients without cards)</summary>

| Tool | Type | What it does |
|---|---|---|
| `analyze` | read | Performance, reports, spend, revenue and Shopify sales questions, period comparisons, diagnosing a drop. Reads only. |
| `research` | read | Competitors and their ads, keyword research (paid or SEO), market and audience research, AI visibility. |
| `optimize` | write | Audits, wasted spend, scaling winners, moving budget. Reads, reports, and queues the recommended changes as approval cards. |
| `create_creative` | write | Ad copy, headlines and descriptions, and written concepts for image or video ads. Writes creative; does not generate images, video or audio. |
| `launch` | write | New campaigns, ad sets or ad groups, audiences, retargeting, duplicating a campaign, A/B tests, proposed as approval cards. |
| `change` | write | One named edit: budget, pause or enable, keywords or negatives, targeting, rename. Opens one approval card. |
| `schedule_task` | write | Recurring work that runs inside Sprites: weekly briefs, monitors, alerts, recurring content. |
| `write_seo_blog_post` | write | A researched blog post for your site, drafted in your CMS and published once approved. |
| `create_seo_page` | write | Create or edit a landing or service page, meta titles and descriptions, schema; a diff card before publishing. |
| `create_aeo_content` | write | Content meant to be cited by ChatGPT, Perplexity, Gemini or AI Overviews: answer, FAQ and comparison pages, llms.txt. |
| `run_task` | write | Anything else: setup, capability questions, cross-channel and multi-step jobs. |
| `linkedin_ads_report` | read | LinkedIn Ads performance: spend, leads, CPL, CTR, reach, period comparisons. |
| `linkedin_forecast` | read | LinkedIn's own forecast for up to 5 audiences: members, cost per lead, CPC and CTR over 30 days. Creates nothing. |
| `linkedin_ads_campaign` | write | Create a LinkedIn campaign: Sponsored Content, lead gen forms, message ads, retargeting. |
| `linkedin_abm_campaign` | write | LinkedIn account-based marketing: target account lists, company matched audiences. |
| `linkedin_ads` | write | Any other LinkedIn Ads task, routed by intent (audit, budget, pause, targeting, creative). |
| `account_status` | read | Which channels are connected in Sprites and how many credits are left. |
| `choose_business` | write | Select which Sprites business the tools work on, by name, or list your businesses. |
| `task_status` | read | Status and result of a Sprites task by its run id. |
| `cancel_task` | write | Stop a running task. |
| `approve_change` | write | Only on clients that do not render the approval card (Codex, Cursor, Claude Code and others): apply or decline a pending change by its gate id, after you confirm it. |

</details>

## Example prompts

1. With Sprites, what happened to conversions last week and which channel caused it?
2. Ask Sprites for our top 10 landing pages by conversion rate this month.
3. Use Sprites to compare organic and paid revenue quarter over quarter in GA4.
4. Have Sprites break down ecommerce revenue by product for the last 30 days.
5. With Sprites, set up a Monday brief on traffic, conversions and the biggest change.
6. Use Sprites to find which Google Ads campaigns bring sessions that never convert.
7. Ask Sprites to create a GA4 audience of people who visited pricing but never purchased.
8. With Sprites, check whether ads personalization is on for our linked Google Ads account.
9. Have Sprites list the organic landing pages that lost the most sessions in 28 days.
10. Use Sprites to explain the traffic spike on the 14th: source, landing page and conversion.

More in [`examples/prompts.md`](examples/prompts.md). Saying "with Sprites" or "use Sprites" helps clients that
rank their own built-in tools first (Cursor, Grok).

## Official server vs this one

**Google Analytics MCP server (googleanalytics/google-analytics-mcp).** Google publishes an official Google Analytics MCP server: reports, funnels, realtime and account summaries. It is read-only, labelled experimental, and runs on your machine with your own Google Cloud credentials.

| | Official / self-hosted | Sprites (this server) |
|---|---|---|
| Where it runs | Your machine, with your Google Cloud credentials | Hosted: paste `https://mcp.sprites.ai/mcp` and sign in |
| Writes | None | GA4 audiences and ads personalization, each an approval card |
| Other channels | GA4 only | GA4 beside Google Ads, Meta, LinkedIn, TikTok, Reddit, Microsoft, Search Console and Shopify |

If you want GA4 reports in a chat and are happy to run a local process, Google's server is the direct route. Use Sprites when the question is which campaign caused the change, or when the answer should become an audience or an ad change.

## FAQ

**Is this a server I have to host?**
No. It is a hosted remote MCP server. Paste `https://mcp.sprites.ai/mcp` into your client and sign in.

**Do I need to know GA4 dimensions and metrics?**
No. You ask the question; Sprites picks the dimensions, runs the report and states what it queried.

**Can it change my GA4 property?**
Only two things, each behind an approval: it can create or archive audiences, and turn on ads personalization for a linked Google Ads account. Reports, events and settings are read-only.

**Which GA4 property does it use?**
The one connected in your Sprites business. If several are connected, name the property in the request.

**Does it handle ecommerce?**
Yes, including item-scoped breakdowns: revenue and units per product.

**Does it cover other channels?**
Yes. The same URL reaches Google Ads, Meta Ads, LinkedIn Ads, TikTok Ads, Reddit Ads, Microsoft Advertising,
Apple Ads, GA4, Search Console, Shopify, SEO and AI visibility, and Google Business Profile, for whatever is
connected in Sprites. See [ads-mcp-servers](https://github.com/sprites-ai/ads-mcp-servers).

**How much does it cost?**
The connector is included in every Sprites plan, and every plan starts with a short trial. See sprites.ai for current plans. GA4 charges its own media
cost as usual.

**The client says it has no tools, or every call is unauthorized.**
Remove the server, re-add it with exactly `https://mcp.sprites.ai/mcp`, and sign in again. Grants are bound to that one URL.

**How do I revoke access?**
Disconnect the connector in your client, or remove the connection in Sprites. The next tool call fails closed.

## Maintained by Sprites

This server is built and run by [Sprites](https://www.sprites.ai), an AI marketing agent for paid ads, SEO and AI visibility.

- Product page: [sprites.ai/mcp/google-analytics](https://www.sprites.ai/mcp/google-analytics)
- Setup guide: [sprites.ai/google-analytics-mcp](https://www.sprites.ai/google-analytics-mcp)
- All Sprites MCP servers: [github.com/sprites-ai](https://github.com/sprites-ai)
- Issues with these docs or configs: open an issue here. Security reports: see [SECURITY.md](SECURITY.md).

Licensed under the [MIT License](LICENSE). The license covers the documentation and configuration files in this repository.
