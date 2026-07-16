# Content OS — run your content brand like a startup

A fork-able Obsidian vault that turns Claude Code into your content team: researcher, strategist, analyst, and producer. Every session makes the system smarter — run 10 beats run 1.

Built and battle-tested by [@gobi_automates](https://instagram.com/gobi_automates). This is the exact system behind posts that pulled 4,000+ likes and 7,000+ comments.

📖 **Prefer a visual walkthrough?** The full illustrated guide (with real dashboard screenshots) is at **[content-os-guide.vercel.app](https://content-os-guide.vercel.app)**.

> **Want the done-for-you version?** The full build-out — trading bots, carousel engine, MCP setup walkthroughs, autodm funnels, and 1-on-1 help — lives inside the Skool community:
> 👉 **[Make Money With AI — join here](https://www.skool.com/make-money-with-ai-fast-7097/about)**

---

## What is a Content OS?

Most creators post from memory and vibes. A Content OS is a folder on your machine where:

1. **Research** happens on command (`/last30days` pulls what people actually said about any topic this month across Reddit, X, YouTube, TikTok, HN)
2. **Every niche has a ledger** (`Topics/<Lane>/STATE.md`) — scoreboard, what worked, what to try next. Claude reads it before producing anything, so it never starts cold.
3. **Analytics close the loop** — Apify scrapes your posts + competitors; Composio pulls your Instagram and YouTube insights; verdicts land in `Analytics/What-Is-Working.md`
4. **Ideas flow through a pipeline** — `Ideas.md → Queue.md → Posted.md`
5. **The vault grows every session.** Claude is instructed to write every insight back as a note. Compounding, not chatting.

## The stack (all free or cheap)

| Tool | Role |
|---|---|
| [Claude Code](https://claude.com/claude-code) | The engine — reads the vault, follows `CLAUDE.md` rules, does the work |
| [Obsidian](https://obsidian.md) | The vault UI — wikilinks, graph view, mobile access |
| [last30days skill](https://github.com/mvanhorn/last30days-skill) | 30-day trend research across 8 platforms |
| [Composio](https://composio.dev) | MCP bridge to **Instagram insights + YouTube analytics** (and 500+ other apps) |
| [Apify](https://apify.com) | Scrape competitor accounts + your own post engagement |
| [NotebookLM MCP](https://github.com/PleasePrompto/notebooklm-mcp) | Deep research notebooks grounded on your sources |

## Quick start

1. **Fork / clone this repo**, open the folder as a vault in Obsidian.
2. **Install Claude Code**, then open a terminal in this folder and run `claude`. It reads `CLAUDE.md` automatically — those are the operating rules.
3. **Edit `CLAUDE.md`**: fill in your handle, niche pillars, and funnel (marked with `<!-- EDIT -->`).
4. **Create your topic lanes**: copy `Topics/_TEMPLATE/` to `Topics/<YourNiche>/` for each content pillar.
5. **Connect the tools** — follow [SETUP.md](SETUP.md) (Composio for IG/YouTube, Apify, NotebookLM, last30days).
6. Say: *"what should I post this week?"* — and watch it ground the answer in your own data.

## The loop

```
/last30days research → Ideas.md → Queue.md → produce → post
        ↑                                        ↓
What-Is-Working.md  ←  Apify/Composio analytics pull
        ↓
Topics/<Lane>/STATE.md retro line  →  next run starts smarter
```

## Folder map

| Folder | What lives there |
|---|---|
| `CLAUDE.md` | Operating rules every Claude session follows |
| `SETUP.md` | How to connect Composio, Apify, NotebookLM, last30days |
| `Topics/` | One `STATE.md` ledger per niche — the self-improving core |
| `Pipeline/` | Ideas → Queue → Posted |
| `Research/` | `/last30days` runs and competitor teardowns |
| `Analytics/` | What's working, craft diagnostics |
| `Monetization/` | Your money map — how content becomes revenue |
| `Learning/` | What you're learning → what you could teach/sell |
| `Strategy/` | Content strategy, brand voice, pillars |

## FAQ

**Do I need to code?** No. Claude Code does the technical parts; you talk to it in plain English.

**Does this only work for Instagram?** No — the system is platform-agnostic. Composio has connectors for YouTube, X, LinkedIn, TikTok analytics too.

**What does it cost?** Obsidian is free. Claude Code needs a Claude subscription. Apify and Composio have free tiers that cover a solo creator.

---

## Go further

This template is the skeleton. Inside the Skool community you get the full muscle:

- The **carousel production engine** (HTML→PNG, pixel-perfect text, $0 per post)
- **AI trading bot** builds (the content franchise that did 7,800+ comments)
- MCP setup walkthroughs, autodm funnel playbooks, weekly reviews of what's working right now
- A community of people building AI-powered income in public

👉 **[Join Make Money With AI on Skool](https://www.skool.com/make-money-with-ai-fast-7097/about)**

*MIT licensed — fork it, remix it, build in public.*
