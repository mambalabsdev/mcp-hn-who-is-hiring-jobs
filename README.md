# Hacker News Who Is Hiring Jobs MCP Server

[![Glama score](https://glama.ai/mcp/servers/mambalabsdev/mcp-hn-who-is-hiring-jobs/badges/score.svg)](https://glama.ai/mcp/servers/mambalabsdev/mcp-hn-who-is-hiring-jobs) [![MCP Registry](https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fregistry.modelcontextprotocol.io%2Fv0%2Fservers%3Fsearch%3Dcom.mambabuilt%252Fmcp-hn-who-is-hiring-jobs%26limit%3D1&query=%24.servers%5B0%5D._meta%5B%22io.modelcontextprotocol.registry%2Fofficial%22%5D.status&label=mcp%20registry&color=blue)](https://registry.modelcontextprotocol.io/v0/servers?search=com.mambabuilt/mcp-hn-who-is-hiring-jobs&limit=1) [![npm version](https://img.shields.io/npm/v/@mambalabsdev/mcp-hn-who-is-hiring-jobs)](https://www.npmjs.com/package/@mambalabsdev/mcp-hn-who-is-hiring-jobs) [![npm downloads](https://img.shields.io/npm/dm/@mambalabsdev/mcp-hn-who-is-hiring-jobs)](https://www.npmjs.com/package/@mambalabsdev/mcp-hn-who-is-hiring-jobs) [![license](https://img.shields.io/github/license/mambalabsdev/mcp-hn-who-is-hiring-jobs)](https://github.com/mambalabsdev/mcp-hn-who-is-hiring-jobs/blob/main/LICENSE) [![mcpservers.org](https://img.shields.io/badge/mcpservers.org-listed-blue)](https://mcpservers.org/servers/mambalabsdev/mcp-hn-who-is-hiring-jobs) <a href="https://serverdex.io/server/com-mambabuilt-mcp-hn-who-is-hiring-jobs?utm_source=badge"><img src="https://serverdex.io/brand/badge.svg" alt="Hn Who Is Hiring Jobs: listed on Serverdex" width="123" height="40" loading="lazy"></a>
[![Indexed on TensorBlock MCP Index](https://mcp-index.tensorblock.co/v1/servers/github-mambalabsdev-mcp-hn-who-is-hiring-jobs-cdb8460f/badge.svg)](https://www.tensorblock.co/mcp/servers/github-mambalabsdev-mcp-hn-who-is-hiring-jobs-cdb8460f)


An MCP server for the Mamba Labs Hacker News Who Is Hiring Jobs actor on Apify. HN hiring threads as rows.

![Hacker News Who Is Hiring Jobs output sample](docs/screenshots/hn-who-is-hiring-jobs.png)

## What's Inside

- [What it does](#what-it-does)
- [Quick start](#quick-start)
- [Prerequisites](#prerequisites)
- [Example prompts](#example-prompts)
- [Tool](#tool)
- [Inputs](#inputs)
- [Pricing](#pricing)
- [Full actor documentation](#full-actor-documentation)
- [License](#license)

## What it does

Takes months (or latest) and optional keyword, remote, and visa filters, and returns one row per job post from the Hacker News Who is hiring threads with company, company domain, roles, location, salary, tech, apply link, and the hiring system behind the apply link.

All of the work runs on Apify. This package is a thin client that starts the actor run, waits for it, and hands back the dataset rows.

## Quick start

You need Node.js 18 or newer and an Apify account with an API token.

Add this to your Claude Desktop config (`claude_desktop_config.json`), Cursor, or any MCP client:

```json
{
  "mcpServers": {
    "mamba-hn-who-is-hiring-jobs": {
      "command": "npx",
      "args": [
        "-y",
        "@mambalabsdev/mcp-hn-who-is-hiring-jobs"
      ],
      "env": {
        "APIFY_TOKEN": "your-apify-token"
      }
    }
  }
}
```

Restart the client. The `search_hn_who_is_hiring` tool appears.

## Prerequisites

- Node.js 18 or newer.
- An Apify API token from [console.apify.com/account/integrations](https://console.apify.com/account/integrations), set as `APIFY_TOKEN`. The server lists its tool without a token; a call needs one.

## Example prompts

- "List remote Python jobs from this month's Hacker News Who is hiring thread."
- "Which companies offering visa sponsorship posted in HN Who is hiring in October?"

## Tool

`search_hn_who_is_hiring`. One tool. Example arguments:

```json
{
  "months": [
    "latest"
  ],
  "keywords": [
    "python"
  ],
  "remote_only": true,
  "max_jobs_per_thread": 50
}
```

## Inputs

Every buyer facing input of the actor. Omitted inputs take the actor's own defaults.

| Input | Type | Required | Description |
|---|---|---|---|
| `months` | array | no | Thread months to read, for example 2026-11, November 2026, or latest. Leave empty for the latest thread. Up to 24 months a run. From Clay, wrap a column in a one item list. |
| `thread_urls` | array | no | Optional: Who is hiring thread links (https://news.ycombinator.com/item?id=...) or item IDs, read in addition to the months. |
| `keywords` | array | no | Keep only posts whose text holds every word of at least one keyword, for example python, staff engineer, or fintech. Leave empty for every post. |
| `remote_only` | boolean | no | yes keeps only posts whose header says remote. Default no. |
| `visa_sponsorship_only` | boolean | no | yes keeps only posts that mention visa or sponsorship and do not rule it out. Default no. |
| `max_jobs_per_thread` | number | no | Job rows to return per thread, 1 to 2,000. A month's thread holds about 200 to 1,000 job posts. |
| `include_description` | boolean | no | yes (default) adds the full post as plain text. The price is the same either way. |
| `max_charge_usd` | number | no | Optional. The run stops before a charge that would pass this amount. Summary rows are always returned. |

## Pricing

Pay per event on Apify, billed to your Apify account. Prices in USD.

| Event | Free plan | Bronze | Silver | Gold |
|---|---|---|---|---|
| `job-post`, one job post | $0.003 | $0.00285 | $0.0027 | $0.00255 |
| `thread-read`, one thread read | $0.001 | $0.00095 | $0.0009 | $0.00085 |
| `apify-actor-start`, per run start | $0.002 | $0.002 | $0.002 | $0.002 |

Non job comments, filtered posts, repeats, failed threads, and refused input are free; each thread read is 0.001 USD. Mamba Labs pays the platform costs of the run, Apify proxy traffic included.

## Full actor documentation

[apify.com/mambalabs/hn-who-is-hiring-jobs](https://apify.com/mambalabs/hn-who-is-hiring-jobs)

## License

MIT. See [LICENSE](LICENSE).
