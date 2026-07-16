# Connections setup

One-time auth steps to wire the Content OS to your accounts. Do these in order of value — Composio + last30days first.

## 1. last30days skill (trend research)

```
npx skills add mvanhorn/last30days-skill
```

Or clone [mvanhorn/last30days-skill](https://github.com/mvanhorn/last30days-skill) into `~/.claude/skills/last30days`. Then run `/last30days <topic>` inside Claude Code. Optional API keys (ScrapeCreators, OpenAI, xAI) unlock more sources — the skill's `doctor` mode tells you what's missing.

## 2. Composio → Instagram insights + YouTube analytics

Composio hosts MCP connectors for hundreds of apps — this is how Claude pulls your real numbers.

1. Sign up at **https://composio.dev** → dashboard → API Keys → copy your key (`ak_…`)
2. Create a hosted MCP session scoped to the apps you want (Instagram, YouTube) and add it:
   ```
   claude mcp add composio <your-hosted-mcp-url>
   ```
3. Restart Claude Code, then say *"pull my Instagram insights"* — Composio shows an authorization link on first tool use. Approve once per app.

Notes:
- Instagram requires a **Professional (Business/Creator)** account linked to a Facebook Page — Instagram's rule, not Composio's.
- YouTube analytics works with any channel you own (Google OAuth).

Unlocks: reach · impressions · profile visits · saves · shares · follows · audience demographics (IG) · views · watch time · subscribers · traffic sources (YT).

## 3. Apify (scraping own + competitor engagement)

1. Sign up at **https://apify.com** (free tier is enough to start) → Settings → Integrations → copy API token.
2. Put it in a local `.env` (never commit it): `APIFY_TOKEN=apify_api_…`
3. Ask Claude to scrape any public account with the `apify/instagram-scraper` actor and write findings into `Analytics/`. Competitor teardowns = cheap strategy.

## 4. NotebookLM MCP (deep research)

Already registered in `.mcp.json`. One-time auth:

```
npx notebooklm-mcp@latest setup_auth
```

Opens Chrome → log into Google once → cookies persist. Then create a notebook per research theme and ask questions grounded on your sources.

## 5. Obsidian

Open this folder as a vault (Open folder as vault). Recommended community plugins:

- [obsidian-smart-connections](https://github.com/brianpetro/obsidian-smart-connections) — semantic linking as the vault grows

## Secrets hygiene

- API keys live in `.env` files or your shell — **never in vault notes** (they get committed).
- `.gitignore` already excludes `.env*` and Obsidian workspace files.
