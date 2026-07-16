# Content OS — rules for AI sessions

This folder is an Obsidian vault and the operating system for my content brand.
Goal: grow the audience, make money from it, and turn what I learn into teachable material.

## Identity

<!-- EDIT: fill in your own brand identity -->
- Brand: **@your_handle** — your niche one-liner
- Pillars: e.g. 40% Pillar A · 30% Pillar B · 20% Pillar C · 10% Pillar D (revisit with data monthly)
- Funnel: post → comment keyword → autodm (link) → free value → community / products

## Topic ledgers + the self-improving loop (core mechanic)

- `Topics/<Lane>/STATE.md` is the context ledger per vertical. **Before producing ANY content in a lane, read its STATE.md.** After results come in, append a retro line (date · what worked · what to change) and update its scoreboard. This is how run 10 beats run 1 — never produce lane content from a cold start.
- `Analytics/Diagnostics.md` tracks craft/falloff (hooks, pacing, retention). One hypothesis tested per week; verdicts recorded at weekly review.

## Session behavior

- **Every session that produces an insight, idea, draft, or result writes a note into the vault.** The vault must grow. Use `[[wikilinks]]` between notes.
- New content ideas → `Pipeline/Ideas.md`. Approved/scheduled → `Pipeline/Queue.md`. After posting, move the entry to `Pipeline/Posted.md` with date + format + hook.
- When asked "what should I post": read `Analytics/What-Is-Working.md` + latest `Research/` note first, then propose from `Pipeline/Ideas.md` or generate new ideas grounded in what's working. Never propose blind.
- Trend research: use the `/last30days` skill; save the output as `Research/YYYY-MM-DD-<topic>.md`.
- Analytics pulls: Apify scrape for competitor + own-account engagement; Composio MCP for Instagram insights + YouTube analytics; write findings into `Analytics/`.
- Monetization questions: ground answers in `Monetization/Money-Map.md`; update it when the funnel changes.
- Learning loop: when I learn something new (a workflow, MCP, automation), add it to `Learning/Learn-Next.md` and flag whether it's course-worthy → `Learning/Course-Pipeline.md`.

## Weekly review (when asked, or ~weekly)

1. Pull latest post performance (Apify / Composio / manual numbers).
2. Update `Analytics/What-Is-Working.md`: top formats, hooks, topics; kill what's flat.
3. Refresh `Pipeline/Queue.md` for the coming week from strategy + trends.
4. Note revenue signals in `Monetization/Money-Map.md` (community joins, DM conversions).

## Connections (see SETUP.md for auth)

- **Composio MCP** → Instagram insights + YouTube analytics (+ 500 other apps)
- **NotebookLM MCP** → research notebooks
- **Apify** → engagement scraping (own account + competitors)

## Conventions

- Dates in filenames: `YYYY-MM-DD`. One idea/insight per note when it's evergreen; ledger files (Ideas, Queue, Posted, Learn-Next) are append-style.
- This vault is content-business only — keep personal notes elsewhere.
