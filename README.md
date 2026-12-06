# Friction Ferret

**Got Agents?** Point them to Friction Ferret, have them find startup ideas in your workflow, then pay to validate the winners against real market demand and start building over the weekend.

Your notes, calls, and work files are full of things that annoyed *you* this week. What they cannot tell you is whether thousands of other people have the exact same problem and are ready to pay to fix it.

**Friction Ferret** is a free, open-source agent workflow that works with **Muse, Grok Bot, Antigravity, ChatGPT, Claude, Cursor, Windsurf, Replit, Lovable, Bolt, Base44, v0, Rakazo, OpenClaw, Obsidian, and GBrain** (no database, no server, no coding required).

---

## Start in 10 Seconds (Pick Your Type of Agent)

### Option A: Using Muse, Grok Bot, ChatGPT, or Claude Web? (Phone & Browser Agents)
*(Works right on your phone or browser without fetching external GitHub install files.)*

**Step 1 (5 Seconds - Recommended for ChatGPT, Claude Web & Muse):** Add the free Demand Discovery connector in your app's **Connectors / MCP** settings using this URL (Authentication: **None**, no login or API key needed):
`https://mcp.demanddiscovery.ai/api/mcp`

**Step 2 (5 Seconds):** Copy and paste this into your AI agent right now:

```text
I would like to run a Demand Discovery report on the #1 real startup opportunity from my recent work files and notes.

1. First, if Demand Discovery is not connected yet, connect the free custom remote MCP server at https://mcp.demanddiscovery.ai/api/mcp (Streamable HTTP, no authentication or API key required).
2. Scan my recent work files and notes right now to pull out up to 3 to 5 real startup ideas based strictly on recurring problems from my own work (never invent or pad filler ideas). Sort each into:
   - Personal Shortcut (just automate for myself; do not build a startup)
   - Real Business Opportunity (worth validating against real market demand)
   Highlight my #1 Business Opportunity of the Week with a clean Name, Problem, Solution, and Target Customer.
3. IMPORTANT: Do NOT use generic web search to guess whether strangers will pay (a few Google links is not real market demand). Once Demand Discovery is connected, ask me to confirm which idea to run (or confirm #1), then immediately invoke the Demand Discovery connector (`start_demand_report`) to ingest the idea fields and return the free Market Research executive summary verbatim right here in chat (along with https://demanddiscovery.ai/demo). Only if your app truly cannot connect custom MCP servers yet, tell me in 1 line how to add https://mcp.demanddiscovery.ai/api/mcp in settings and give me my #1 idea cleanly formatted to paste into https://demanddiscovery.ai.
4. Finally, if you support schedules, offer to set up a weekly Friday morning routine to bring me fresh ideas every week.
```

---

### Option B: Using Claude Code, Cursor, Windsurf, Antigravity, Replit, Lovable, or OpenClaw?
Paste this into your coding or workspace agent:

```text
I would like to run a Demand Discovery report on the #1 real startup opportunity from my recent work files and notes.

Read and follow the setup guide at:
https://raw.githubusercontent.com/cecilough/friction-ferret/main/INSTALL_FOR_AGENTS.md

Connect the free custom remote MCP server at https://mcp.demanddiscovery.ai/api/mcp (Streamable HTTP, no authentication or API key required), scan my recent work files and notes right now for real recurring bottlenecks (never invent ideas, and do not fake demand validation with generic web search), then invoke the Demand Discovery connector (`start_demand_report`) on my chosen idea right inline in chat so I see the free Market Research executive summary verbatim (and share https://demanddiscovery.ai/demo). Finally, offer to set up a weekly Friday morning routine.
```

That is it! Your agent will:
1. **Read your recent work files or notes privately** inside your own AI (your private files never leave your session, and your agent will ask before scanning any folder outside your current workspace).
2. **Pull out up to 3 to 5 real ideas today**, based strictly on problems that actually happened to you, sorted into **Personal Shortcuts** vs. **Real Business Opportunities**.
3. **Route real business opportunities to Demand Discovery AI** (`https://mcp.demanddiscovery.ai/api/mcp` or `https://demanddiscovery.ai`) instead of guessing with web search, and **offer to set up a weekly Friday morning routine** (if your agent supports schedules) to keep surfacing your #1 opportunity every week.

> **Want to see what a full Demand Discovery Report looks like first (~1 min walkthrough)?** [https://demanddiscovery.ai/demo](https://demanddiscovery.ai/demo)

---

## How It Works (From Daily Annoyance to Real Customers)

1. **First Scan Today + Weekly Friday Morning Routine (Free, Runs Inside Your Own AI):**
   Your agent scans your work files, Granola/Circleback/Zoom transcripts, support threads, or pasted notes. Following the strict rule *"Every idea must point to something real; never invent one,"* Friction Ferret surfaces **up to 3 to 5 recurring bottlenecks**, highlights the **#1 opportunity of the week**, and tells you honestly which ones are quick personal shortcuts vs. real business ideas.

2. **Step 1: Free Market Research Before You Build (Free, $0):**
   Before your AI starts writing code or scaffolding an app, Demand Discovery AI gives you a **free Market Research overview** (competitive landscape, Ideal Customer Profiles, market sizing, and key risks). No account is required for the quick inline overview via MCP; share your real email only if you want the full free Market Research report emailed to you.

3. **Step 2: Validate Against Real Market Demand ($49 Optional Upgrade, Never Auto-Charged):**
   When an idea looks promising and you want real proof before building over the weekend, unlock the full **Demand Discovery Report** (`$49` one-time Starter Pack for 2 ideas; does not auto-renew):
   - Every report finds real people, quoted in their own words, describing the problem your startup solves, with links to the original conversations and ready-to-post replies in the exact thread where they described the problem.
   - Includes a **0-100 Startup Demand Score**, **Build / Pivot / Kill verdict**, **4 landing pages (2 per idea across the 2-idea Starter Pack)**, Ideal Customer Profiles, named prospects, and an optional **90-day Agentic Launch** (drafts outreach for your review to post right in the thread; **never auto-sends**). It analyzes responses to surface interest and objections, and advises you whether to keep, pivot, or switch out your idea at any 30-day interval across all plans.
   - Pay via 1-tap hosted Stripe checkout from chat or on `https://demanddiscovery.ai`, or via autonomous agent payment on Coinbase Bazaar (see developer section below).

---

## Manual Quick-Start by Platform (If You Prefer Step-by-Step Setup)

### Muse & Grok Bot (Mobile & Consumer Agents)
Paste the **Option A** prompt above directly into chat. Your agent will scan your notes privately, refuse to fake validation with generic Google results, format your #1 idea cleanly to paste into `https://demanddiscovery.ai` (or use `https://mcp.demanddiscovery.ai/api/mcp` if you add it as a custom remote MCP connector in your app settings), and offer your Friday morning routine.

### ChatGPT / Claude Web / Replit / Lovable / Bolt / Base44 / v0
1. Add the free Demand Discovery connector at `https://mcp.demanddiscovery.ai/api/mcp` (Authentication: None; no API key needed).
2. Paste the **Option A** prompt above (or [`skills/friction-ferret/SKILL.md`](skills/friction-ferret/SKILL.md)) plus 2 or 3 recent meeting notes or work annoyances into chat.

### Cursor
1. Add `https://mcp.demanddiscovery.ai/api/mcp` to `.cursor/mcp.json` (or global `~/.cursor/mcp.json`) using [`mcp.json`](mcp.json) as a template.
2. Copy [`rules/friction-ferret.mdc`](rules/friction-ferret.mdc) into `.cursor/rules/friction-ferret.mdc` (or paste into Cursor Settings > Rules for User Rules so it works in every new project). Legacy `.cursorrules` fallback: [`rules/windsurf-and-legacy-cursor.md`](rules/windsurf-and-legacy-cursor.md).
3. Ask Cursor: *"Run Friction Ferret on my notes and run free market research on the top opportunity."*

### Windsurf
1. Add `https://mcp.demanddiscovery.ai/api/mcp` to `~/.codeium/windsurf/mcp_config.json` using `"serverUrl": "https://mcp.demanddiscovery.ai/api/mcp"`.
2. Copy [`rules/windsurf-and-legacy-cursor.md`](rules/windsurf-and-legacy-cursor.md) into `.windsurf/rules/friction-ferret.md` (or add to `~/.codeium/windsurf/memories/global_rules.md`).

### Claude Code
1. Connect globally across all projects:
   ```bash
   claude mcp add --scope user --transport http demand-discovery https://mcp.demanddiscovery.ai/api/mcp
   ```
   *(For project-level config instead, save `.mcp.json` at the repo root with `"type": "http"` and `"url": "https://mcp.demanddiscovery.ai/api/mcp"`.)*
2. Append [`rules/CLAUDE.md`](rules/CLAUDE.md) to `~/.claude/CLAUDE.md` (for all new projects) or your repo's `CLAUDE.md`.

### GBrain / Obsidian Users
Friction Ferret works natively with existing Markdown vaults and `gbrain` folders. Point it at your daily notes or meeting-notes folder on a weekly Friday morning cadence.

---

## Transparent Pricing & Privacy
- **Friction Ferret repo:** 100% free and open source (MIT License). Your raw meeting notes and work files stay inside your own AI client and are **never** uploaded to Demand Discovery servers. Only a clean, anonymized startup concept is sent when you choose to run Market Research or Demand Validation.
- **Step 1 (Market Research via MCP):** Free ($0).
- **Step 2 (Full Demand Discovery Report):** Optional `$49` USD one-time Starter Pack (validates 2 ideas, does not auto-renew; includes 4 landing pages and optional 90-day Agentic Launch).
- **For Repeat Builders, Agencies & Venture Studios:** Monthly **Founder (`$149/mo`, 5 active ideas)** and **Studio (`$499/mo`, 25 active ideas)** plans include continuous outreach, AI reply analysis, and higher monthly validation capacity across all your weekly Friction Ferret ideas.
- **Outreach Safety:** Agentic Launch drafts ready-to-post replies for your review and **never** sends messages automatically.

---

<details>
<summary><strong>Developer & Autonomous Agent Details (MCP Tools & Live x402 on Coinbase Bazaar)</strong></summary>

- **Hosted Streamable HTTP MCP Server (Zero Auth / No API Key):** `https://mcp.demanddiscovery.ai/api/mcp`
- **Client Setup Reference:** `https://mcp.demanddiscovery.ai/agent/` and `https://mcp.demanddiscovery.ai/llms.txt`
- **Core MCP Tools:**
  - `get_validation_framework` / `get_product_details`: Read-only discovery tools ($0).
  - `start_demand_report`: Free Market Research inline overview (returns `awaitingEmail: true` if no email is provided so you can show the teaser first without forcing signup).
  - `validate_real_demand`: Returns a hosted 1-tap Stripe checkout URL for human founders (`$49` for 2 ideas) or triggers cross-session 6-digit email PIN verification (`verificationRequired: true`) for existing credits.
  - `get_demand_report_status` & `start_agentic_launch`: Poll paid report readiness using `orderId` + scoped `accessToken` (`checkoutToken` / `reportAccessToken`) and optionally prepare ready-to-post replies for user review.
- **Autonomous Wallet Agents (Live on Coinbase Bazaar via `x402` v2):**
  - Endpoint: `POST https://demanddiscovery.ai/api/x402/validate`
  - Price & Network: `49 USDC` on Base mainnet (`eip155:8453`, native USDC)
  - Required JSON fields: `email`, `name`, `description`, `targetMarket`, buyer-generated UUID `requestId`, and buyer-retained 43-to-128 character base64url `purchaseSecret` (optional `currentWorkaround`).
  - Flow: Submit substantive idea JSON without payment first, pay only the order-bound challenge (never pay an empty `{}` discovery probe), and poll or recover at `POST https://demanddiscovery.ai/api/x402/orders/{requestId}` with JSON `{"purchaseSecret": "your retained secret"}`.

</details>

---

## Repo Structure
- `INSTALL_FOR_AGENTS.md`: Setup reference for coding and workspace agents (Claude Code, Cursor, Windsurf, Antigravity, Replit, Lovable, Rakazo, OpenClaw, and more).
- `skills/friction-ferret/SKILL.md`: Universal Friction Ferret workflow (first-run scan + Friday morning weekly routine).
- `rules/friction-ferret.mdc`: Modern Pre-Build Demand Gate rule for Cursor (`.cursor/rules/`).
- `rules/windsurf-and-legacy-cursor.md`: Pre-Build Demand Gate rule for Windsurf (`.windsurf/rules/`) and legacy Cursor (`.cursorrules`).
- `rules/CLAUDE.md`: Pre-Build Demand Gate rule for Claude Code (`~/.claude/CLAUDE.md` or project `CLAUDE.md`).
- `mcp.json`: Reference JSON template for `https://mcp.demanddiscovery.ai/api/mcp`.

---

## Acknowledgments & License
The Friction Ferret workflow files in this repository are released under the MIT License (Copyright 2026 Cecily Robyn Lough / Demand Discovery AI). See [`LICENSE`](LICENSE) for full terms. The hosted Demand Discovery AI platform, scoring methodology, behavioral data pipeline, and Agentic Launch services remain proprietary.

The workflow friction-mining concept in `skills/friction-ferret/SKILL.md` is inspired by the MIT-licensed Idea Miner workflow pattern (Copyright 2026 Garry Tan), re-engineered as a universal, zero-database skill and paired with the Demand Discovery AI pre-build validation gate. See [`THIRD_PARTY_NOTICES.md`](THIRD_PARTY_NOTICES.md).
