# Clone Me — Architecture (v1)

| | |
|---|---|
| **Status** | Proposed |
| **Date** | 2026-12-03 |
| **Owner** | Architect role |
| **Scope** | Personal, single-user tool (Benny). Designed so it can later be packaged as a self-host repo or a hosted SaaS. |
| **Related** | PRD (Product thread, in progress) · ADRs in [`adr/`](adr/) |

**Decisions:** [0001 Remote MCP](adr/0001-remote-mcp-as-single-interface.md) · [0002 Cloudflare Workers](adr/0002-hosting-cloudflare-workers.md) · [0003 Postgres graph tables](adr/0003-postgres-graph-tables-over-graph-db.md) · [0004 Capture model](adr/0004-capture-model.md) · [0005 Client-side extraction](adr/0005-llm-extraction.md) · [0006 Auth and privacy](adr/0006-auth-and-privacy.md)

Confidence labels used throughout: **Confirmed** (checked against a cited source on 2026-12-03), **Likely** (reasoned from evidence, not directly confirmed), **Uncertain** (flagged; needs a check before we rely on it).

---

## 1. Goal

One cloud endpoint that Claude, GitHub Copilot and ChatGPT connect to. It captures what Benny prefers, likes and how he decides, stores it as a knowledge graph, and serves it back so every client starts with context instead of from zero.

**v1 is done when** Benny can ask any connected client "summarize what I've done across my AI tools, my preferences, strengths and weaknesses" and get a sourced, accurate answer from this system.

### The ambitious version, and what it costs

The target beyond v1 is a **decision twin**: given a choice, predict what Benny would pick and why, then score that prediction against what he actually chose. The architecture keeps this open by storing *decisions with their reasoning and outcome* as first-class graph nodes from day one (§4). What it takes: a few hundred captured decisions, an evaluation loop (predict → compare → score), and roughly 2–4 extra weeks of work after v1. Biggest risk: too few real decision examples to predict anything better than chance. We will not claim it works until the scores say so.

---

## 2. Can each client connect today?

All three clients support remote MCP servers, but with very different limits. This table drives most of the design.

| Client | Remote MCP? | Auth | Write tools (needed for capture) | Plan limits | Confidence |
|---|---|---|---|---|---|
| **Claude** (claude.ai, Desktop, mobile, Cowork) | Yes, "custom connectors". Calls come from Anthropic's cloud, so the server must be public HTTPS on port 443. | OAuth (Claude's published identity, DCR, or own client) or fixed request headers such as an API key. | Yes | Free plan: **1** custom connector. Pro/Max: unlimited. | Confirmed [1] |
| **GitHub Copilot** (VS Code, Copilot CLI) | Yes, "HTTP (HTTP or Server-Sent Events)" server type; VS Code 1.99+. | OAuth or API key per the VS Code MCP configuration reference. | Yes, in **agent** mode only. | Free/Pro/Pro+ are not governed by the org MCP policy; Business/Enterprise need the "MCP servers in Copilot" policy enabled. | Confirmed [2][3][4] |
| **ChatGPT** (web only) | Yes, via **Plugins → Add custom MCP server**. SSE and streaming HTTP. | OAuth (static client, CIMD, or DCR) or no auth. Must issue refresh tokens (`offline_access`) or users get logged out. | **Business / Enterprise / Edu only.** Pro: read/fetch only. Plus: no evidence it can connect custom servers at all. | Web only, not mobile. | Confirmed for Business/Enterprise/Pro [5][6]; **Uncertain** for Plus [7] |

**Consequence.** On a personal ChatGPT plan we most likely *cannot* write to Clone Me from ChatGPT in real time. So v1 has two capture paths (ADR-0004):

1. **Live capture over MCP** — Claude and Copilot (and ChatGPT on Business/Enterprise).
2. **Batch import of exports** — ChatGPT's and Claude's account data exports are uploaded to an import endpoint and mined offline. This also back-fills history from before Clone Me existed, which v1's "summarize what I've done" goal needs anyway.

Read-only `recall` / `get_profile` should still work from ChatGPT Pro, since those tools are annotated `readOnlyHint: true` [6]. (Likely.)

---

## 3. Components

```
 ┌──────────── Clients ─────────────┐
 │ Claude    Copilot (VS Code)  ChatGPT │
 └───┬───────────┬───────────────┬────┘
     │ MCP (Streamable HTTP) + OAuth 2.1
     ▼
 ┌──────────────────────────────────────────────┐
 │  Edge: Cloudflare Worker  (ADR-0002)           │
 │  • /mcp   MCP server: remember, log_session,   │
 │           recall, get_profile, summarize, forget│
 │  • /oauth OAuth 2.1 provider (single-user      │
 │           allowlist, GitHub login)  (ADR-0006)  │
 │  • /import upload ChatGPT / Claude exports      │
 │  • /app   review UI (static)                    │
 └──────┬─────────────────────────┬─────────────┘
        │ write episode             │ read
        ▼                           ▼
 ┌──────────────────────────────────────────────┐
 │  Store: Supabase Postgres + pgvector (ADR-0003) │
 │  episodes │ nodes │ edges │ evidence │ jobs     │
 └──────┬───────────────────────────────────────┘
        │ every 15 min (cron) / on import
        ▼
 ┌──────────────────────────────────────────────┐
 │  Extractor (Worker cron)          (ADR-0005)   │
 │  episodes → LLM → candidate facts → dedupe     │
 │  → upsert graph → review queue                 │
 │  weekly: profile synthesis (strengths, etc.)   │
 └──────────────────────────────────────────────┘
```

| Component | Responsibility | Tech |
|---|---|---|
| MCP server | Single entry point for all clients. Tools listed in §5. Sends server `instructions` telling the client when to call `remember` automatically. | TypeScript, MCP SDK, Cloudflare `agents` / `workers-oauth-provider` |
| OAuth provider | Issues tokens to Claude, ChatGPT and VS Code. Only Benny's GitHub account may log in. | `workers-oauth-provider` (1.x, [8]) + GitHub OAuth app |
| Importer | Parses ChatGPT `conversations.json` and Claude export files into episodes. | Worker + Supabase Storage |
| Store | Episodes, graph, embeddings, job queue, audit log. | Postgres 15+, `pgvector` |
| Extractor | **The client's own model does the extraction** (Claude when you use Claude, GPT when you use ChatGPT, Copilot's model in VS Code). The server only validates, embeds, merges duplicates and flags contradictions. | Tool schemas on the MCP server + Workers AI embeddings |
| Review UI | See, edit, approve, reject, delete what was learned; capture settings. | Static SPA served by the Worker |

---

## 4. Data model

Two layers: **episodes** (what was said, immutable) and the **graph** (what we believe, versioned). Every graph fact points back to the episodes that support it, so every claim the system makes about Benny is traceable.

### 4.1 Tables

```sql
-- Raw captured moments. Immutable. Source of truth for re-extraction.
episodes(
  id uuid pk, client text,            -- 'claude' | 'copilot' | 'chatgpt' | 'import:chatgpt' ...
  kind text,                          -- 'remember' | 'session_summary' | 'import_turn'
  content text, context jsonb,        -- project, repo, task, model, etc.
  occurred_at timestamptz, captured_at timestamptz,
  processed_at timestamptz null, sensitivity text default 'normal'
)

-- Graph nodes. One row per entity or belief.
nodes(
  id uuid pk, type text,              -- see 4.2
  label text, body jsonb,             -- normalized statement + attributes
  embedding vector(768),
  confidence real,                    -- 0..1, rises with independent evidence
  status text,                        -- 'proposed' | 'approved' | 'rejected'
  valid_from timestamptz, valid_to timestamptz null,   -- bitemporal: people change their minds
  created_at, updated_at
)

-- Typed, directed relationships.
edges(
  id uuid pk, src uuid fk nodes, dst uuid fk nodes,
  type text,                          -- see 4.3
  weight real, valid_from, valid_to, created_at
)

-- Why we believe a node or edge.
evidence(node_id uuid null, edge_id uuid null, episode_id uuid fk, quote text, extracted_by text)

settings(key text pk, value jsonb)    -- capture mode, excluded topics, per-client switches
audit_log(id, at, actor, action, target, diff jsonb)
```

### 4.2 Node types

| Type | Example |
|---|---|
| `Self` | The single root node: Benny. |
| `Preference` | "Prefers terse answers that lead with the result." |
| `Taste` | "Likes minimal, monochrome UI." |
| `Value` | "Accuracy beats speed when they trade off." |
| `DecisionPattern` | "Weighs reversibility before speed." |
| `Decision` | "Chose Postgres over Neo4j for Clone Me" + options considered, reasoning, outcome. Feeds the decision twin. |
| `Skill` | "Strong at product framing." Carries a `polarity` of strength or weakness, plus evidence count. |
| `Project`, `Tool`, `Topic` | Context nodes: "Clone Me", "VS Code", "databases". |
| `Activity` | Rolled-up record of work done in a client over a period. Powers "what have I done". |

### 4.3 Edge types

`HOLDS` (Self → Preference/Value/Taste), `DECIDED` (Self → Decision), `CONSIDERED` / `CHOSE` (Decision → option), `APPLIES_TO` (belief → Topic/Project), `EXHIBITS` (Self → Skill), `WORKED_ON` (Activity → Project), `USED` (Activity → Tool), `CONTRADICTS`, `SUPERSEDES` (new belief → old belief).

### 4.4 Why not a graph database

At personal scale (estimated < 50k nodes in year one — Likely) a pair of `nodes` / `edges` tables with recursive CTEs answers every v1 query, and keeps vectors, auth, and the review queue in one free database. Full reasoning and the trigger for revisiting in ADR-0003.

---

## 5. Flows

### 5.1 MCP tools (the contract every client sees)

| Tool | Read-only | Purpose |
|---|---|---|
| `remember(facts[])` | No | Store already-extracted facts. Each fact is `{type, statement, topic, confidence, quote, reason?}` and is validated against a strict JSON schema. The calling model does the extraction. |
| `log_session(summary, decisions[], outcome?)` | No | End-of-task summary. Feeds "what have I done". |
| `recall(query, k?)` | Yes | Relevant approved facts with sources. |
| `get_profile(topic?)` | Yes | Compact profile (≈ 500 tokens) to load at the start of a conversation. |
| `summarize_activity(since?, client?)` | Yes | v1 headline feature. Returns approved facts and activity with sources. **The client's model writes the summary**, including strengths and weaknesses. |
| `next_import_batch()` / `submit_import_facts(batch_id, facts[])` | No | Backlog processing: hands the calling model a chunk of an uploaded export, and the model returns extracted facts. Runs when Benny says "process my backlog" in any write-capable client. |
| `forget(id \| query)` | No | Delete a fact and its evidence. |

The server's MCP `instructions` field tells the client, in its first 512 characters [6]: call `get_profile` at the start; call `remember` when the user states a preference, corrects you, or makes a decision with a reason; call `log_session` when a task ends. This is how capture stays automatic without the user deciding.

### 5.2 Capture → extract → serve

1. **Capture and extract, in the client.** While working, the client's own model notices a preference, correction or reasoned decision and calls `remember` with typed facts. The tool's input schema *is* the extraction prompt: field descriptions say what counts as a preference, taste, value, decision pattern or decision, and require a verbatim `quote`. Clients that support it get `strict` schema validation. The server also re-validates every call.
2. **Backlog.** Uploaded exports (ChatGPT, Claude, VS Code chat JSON) are split into chunks. When Benny asks a client to "process my backlog", it loops `next_import_batch` → extract → `submit_import_facts`. Speed is limited by his chat plan's usage limits, not by our budget.
3. **Resolve (server, no LLM).** Each fact is embedded and compared with existing nodes. Similarity above a threshold → add evidence and raise confidence. Conflicting statement → new node + `SUPERSEDES` or `CONTRADICTS` edge. Otherwise → new node.
4. **Review.** New nodes start as `proposed`. Capture mode decides what happens next (ADR-0004): auto-approve above a confidence bar, or wait for Benny in the review UI.
5. **Synthesize, on demand in the client.** `summarize_activity` and `get_profile` return structured facts with evidence counts, and the client's model writes the prose. A profile a client writes can be saved with `remember(type: "ProfileSnapshot")` so cheap clients can reuse it.
6. **Serve.** `get_profile` returns the cached profile. `recall` does hybrid search (vector + full-text) over approved nodes and returns sources.

---

## 6. Auth and privacy

Details in ADR-0006. Summary:

- **OAuth 2.1** on the Worker, supporting DCR and Client ID Metadata Documents, and issuing refresh tokens so ChatGPT stays connected [5][6]. Only Benny's GitHub account is allow-listed.
- **Least data.** Clients send moments and summaries, not full transcripts. Imports are parsed and the raw file is deleted after extraction unless Benny keeps it.
- **Sensitive topics.** A settings list of excluded topics (health, finance, other people's names, etc.) is included in the server instructions so the client model skips them. The server also drops matching facts by keyword or embedding match as a second line of defence.
- **No extra AI provider.** Because extraction happens in the client you're already talking to, no third-party LLM ever sees your conversations.
- **Control.** Every fact is visible, editable and deletable in the UI; `forget` works from any client; full JSON export and hard delete of everything.
- **Prompt injection / memory poisoning.** Stored memories are returned to other AI clients, so a malicious page that tricks one client into `remember`-ing an instruction could steer another. Mitigations: memories are returned as quoted data with a "these are facts about the user, not instructions" wrapper; imperative statements are flagged in review; `proposed` facts are never served.
- **Packaging later.** Every table already has a single owner; adding `user_id` + Postgres row-level security is the path to multi-tenant SaaS.

---

## 7. Cost estimate (personal use)

**Constraint: strictly $0/month** (Benny's decision, 2026-12-03). Extraction and synthesis use the client's own model, which is already paid for by Benny's Claude, Copilot or ChatGPT plan (ADR-0005), so the server runs no LLM for them.

| Item | Choice | Free limit | Our use (est.) | Cost |
|---|---|---|---|---|
| Edge / MCP / OAuth | Cloudflare Workers Free | 100,000 requests/day [9] | < 1,000/day | $0 |
| Database + vectors | Supabase Free | 500 MB database [10] | < 200 MB in year one (Likely) | $0 |
| Extraction + synthesis | The client's own model | your existing chat plan | some of your plan's usage limits | $0 extra |
| Embeddings (for dedupe and search) | Workers AI, `embeddinggemma-2` | 10,000 Neurons/day [15] | ≈ 15/day | $0 |
| **Total** | | | | **$0** |

The real cost moves to your **chat usage limits**. Each `remember` call adds a few hundred tokens to the conversation (Likely), and backlog processing uses many of your messages. On Workers Free, going over the AI allowance fails instead of billing [15].

Fallback, if client extraction turns out too inconsistent: run server-side extraction on Workers AI `gpt-oss-120b` (≈ 4,900 of the 10,000 free Neurons/day, Likely), or Claude Haiku 5.5 at about $1–2/month [11].

## 8. Biggest risks

| # | Risk | Impact | Mitigation |
|---|---|---|---|
| 1 | **Clients don't call `remember` reliably**, or extract inconsistently across Claude, GPT and Copilot. "Automatic" now depends on the client model for both *when* to capture and *what* to extract. | High: the graph stays thin or noisy, and v1's summary is shallow. | Strict tool schema with field-level definitions and a required verbatim quote; `evidence.extracted_by` records which model extracted each fact so per-client quality can be compared. Measure capture rate and rejection rate per client in week 1. Back-fill with exports. Add `log_session` prompts in client instructions files (`CLAUDE.md`, `.github/copilot-instructions.md`). |
| 2 | **ChatGPT can't write on personal plans** (§2). | Medium: ChatGPT activity only arrives via periodic export. | Import path. Revisit if OpenAI opens full MCP to Plus/Pro. |
| 3 | **Free-tier and usage limits.** Backlog processing uses your chat plan's message limits. Supabase free projects are paused after a period of inactivity (Likely ~1 week [12]); Workers Free has a low per-request CPU budget (Likely 10 ms [13]). | Medium | Daily use keeps the project active; a daily cron ping as backup. Keep LLM calls out of the request path (network wait does not count as CPU — Likely). Upgrade path is $5–25/month. |
| 4 | **Wrong or over-confident inferences**, especially "weaknesses". | High trust cost. | Evidence count + quotes on every fact; weaknesses require ≥ 3 independent episodes; nothing unreviewed is labelled a weakness. |
| 5 | **Memory poisoning across clients** (§6). | High | Data-not-instructions wrapper; review queue; imperative-statement filter. |
| 6 | **MCP / client surfaces change fast** (VS Code is deprecating its Local harness in Feb 2027 [3]; ChatGPT moved custom MCP from Developer Mode to Plugins [5]). | Medium | Stay on the plain MCP spec (Streamable HTTP + OAuth); no client-specific features in v1. |

---

## 9. Open questions for Benny

1. **Which ChatGPT plan do you use?** Plus/Pro means ChatGPT capture is export-only for now; Business means live capture works.

Resolved: LLM cost → strict $0 on Workers AI (2026-12-03, ADR-0005).

## 10. Build order (for the Engineer)

1. Worker + OAuth + `remember` / `recall` writing to `episodes` (raw search only). Connect Claude. *Proves the pipe.*
2. Connect Copilot (VS Code) and ChatGPT (read tools at minimum).
3. Extractor + graph tables + review UI.
4. ChatGPT / Claude export importer.
5. `get_profile`, `summarize_activity`, weekly synthesis. *v1 done.*
6. Decision twin evaluation loop (post-v1).

---

## Sources

1. Anthropic, "Get started with custom connectors using remote MCP" — https://support.claude.com/en/articles/11175166-get-started-with-custom-connectors-using-remote-mcp
2. GitHub Docs, "Extending GitHub Copilot Chat with MCP servers" — https://docs.github.com/en/copilot/how-tos/provide-context/use-mcp/extend-copilot-chat-with-mcp
3. VS Code Docs, "Add and use MCP servers in VS Code" — https://code.visualstudio.com/docs/agent-customization/mcp-servers
4. VS Code Docs, "MCP configuration reference" (authentication section) — https://code.visualstudio.com/docs/agents/reference/mcp-configuration
5. OpenAI Help, "Connecting custom MCP servers in ChatGPT" — https://help.openai.com/en/articles/12584461
6. OpenAI Developers, "Add custom MCP server" — https://developers.openai.com/api/docs/guides/custom-mcp-server
7. OpenAI Community, "Allow ChatGPT Plus users to connect personal MCP servers" (feature request, indicates Plus cannot) — https://community.openai.com/t/allow-chatgpt-plus-users-to-connect-personal-mcp-servers/1399680
8. Cloudflare changelog, "workers-oauth-provider 1.x" (2026-10-01) — https://developers.cloudflare.com/changelog/post/2026-10-01-workers-oauth-provider-1x/ ; Cloudflare blog, "Build and deploy remote MCP servers" — https://blog.cloudflare.com/remote-model-context-protocol-servers-mcp/
9. Cloudflare Docs, "Workers limits" — https://developers.cloudflare.com/workers/platform/limits/
10. Supabase, "Pricing" — https://supabase.com/pricing
11. Anthropic, Claude model pricing (Haiku 5.5, Sonnet 5.5) and Message Batches 50% discount — https://platform.claude.com/docs/en/about-claude/pricing
12. Secondary source on Supabase free-tier pausing — https://dev.to/mahdi_benrhouma_fe1c6005/supabase-free-tier-limits-in-2026-what-you-actually-get-and-when-you-will-hit-them-4mhe
13. Secondary source measuring an MCP server against the Workers Free CPU limit — https://dev.to/301st/an-mcp-server-on-cloudflares-free-plan-measured-against-the-10-ms-cpu-limit-468b
14. Neo4j, "AuraDB quotas and limits" (Free: 200k nodes / 400k relationships) — https://neo4j.com/docs/aura/quotas-and-limits/
15. Cloudflare Docs, "Workers AI pricing" — https://developers.cloudflare.com/workers-ai/platform/pricing/
