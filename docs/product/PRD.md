# Clone Me — v1 Product Spec (PRD)

| | |
|---|---|
| **Status** | Draft for review |
| **Owner** | Product |
| **Phase** | 1 — personal tool (single user: Benny) |
| **Last updated** | 2026-12-03 (rev 2: client-side extraction, strict $0) |
| **Related** | Architecture ADRs, esp. ADR-0004 capture model and ADR-0005 extraction by the client's own model |

This spec says *what* v1 must do and how we will know it works. It avoids
choosing technologies; the architecture doc owns that. One product decision
does shape it: **the AI client Benny is talking to does the extraction and the
summary writing** (Benny's call, 2026-12-03), and Clone Me itself stores,
checks and serves the facts. Where a client's
capability constrains the product, the fact is cited (see [Sources](#sources)).

---

## 1. Problem

Benny works across several AI assistants (Claude, GitHub Copilot, ChatGPT).
Each one starts every conversation knowing little or nothing about him, and
whatever one assistant learns stays locked inside that product. As a result:

- He repeats the same preferences and context in every tool.
- No single place shows what he has actually done with AI, across all tools.
- Nobody, including Benny, has an evidence-based view of his working
  preferences, strengths and weaknesses.

## 2. Objective

Build one portable, user-owned **model of Benny** that every AI client he uses
can write to and read from, and that can answer, with evidence:

> *"What has Benny done across his AI tools, what does he prefer, and where is
> he strong or weak?"*

Phase 1 proves this works for Benny alone. Phase 2 packages it for other people
(either a self-setup repo or a hosted service — decided after Phase 1).

## 3. Users

| User | Phase | Needs |
|---|---|---|
| **Owner** (Benny) | 1 | Capture without effort, see and correct what was learned, get the summary, have every AI client use it. |
| **AI client** (Claude, Copilot, ChatGPT acting for the owner) | 1 | A simple way to send what it learned and to ask what it should know before answering. |
| **Future self-hosting user** | 2 | Set it up from a repo in under an hour. |
| **Future hosted user** | 2 | Sign up, connect clients, no infrastructure. |

## 4. User stories

Priority: **P0** = required for v1 done, **P1** = should have in v1, **P2** = later.

### Capture
| ID | Story | Pri |
|---|---|---|
| C1 | As the owner, I connect Claude to Clone Me once, and from then on it records important things about me without me asking. | P0 |
| C2 | As the owner, I connect GitHub Copilot (in my IDE) the same way. | P0 |
| C3 | As the owner, I get my ChatGPT history into Clone Me, even if live connection is not possible on my plan. | P0 |
| C4 | As the owner, I upload my past conversation history from each tool, then say "process my backlog" in Claude or Copilot, and it turns that history into facts. | P0 |
| C5 | As the owner, I can configure capture per client: **automatic** (default), **ask me first**, or **off**. | P0 |
| C6 | As the owner, I can exclude topics or categories from capture (e.g. health, finances, other people). | P1 |
| C7 | As the owner, I can pause all capture with one switch. | P1 |

### Understand (what the system builds)
| ID | Story | Pri |
|---|---|---|
| U1 | Every captured item records **which client and model extracted it**, **when**, and **what it came from** (a verbatim quote or link back to the conversation). | P0 |
| U1b | Clone Me rejects items that are malformed, lack a quote, or fall in an excluded topic, whichever client sent them. | P0 |
| U2 | Items are classified into the v1 categories in §6. | P0 |
| U3 | When a new item contradicts an older one, the newer one wins by default and the older one is kept as history, not silently deleted. | P0 |
| U4 | Repeated evidence raises confidence; a single mention stays low confidence. | P1 |
| U5 | Items are linked to each other (e.g. a decision linked to the preference that drove it). | P1 |

### Use
| ID | Story | Pri |
|---|---|---|
| S1 | As the owner, I ask any connected client for a **"Me summary"**: what I've done across all AI tools, my preferences, my strengths and my weaknesses, each claim backed by evidence. The client writes it from the facts Clone Me returns. | P0 |
| S2 | As an AI client, I can ask "what should I know about Benny for *this* task?" and get a short, relevant answer. | P0 |
| S3 | As the owner, I can also view the facts behind the summary on a web page. | P1 |
| S4 | As the owner, I can filter the summary by time range or by client. | P1 |
| S5 | As the owner, I can ask "what would I choose here, and why?" and score the answer (decision twin — see §9). | P2 |

### Control
| ID | Story | Pri |
|---|---|---|
| P1 | As the owner, I can browse everything Clone Me knows about me. | P0 |
| P2 | As the owner, I can edit or delete any item, and deletion is permanent (§7). | P0 |
| P3 | As the owner, I can review new items before they are trusted (review queue), or turn the queue off. | P1 |
| P4 | As the owner, I can export everything in an open format. | P1 |
| P5 | As the owner, I can delete everything in one action. | P0 |

## 5. Scope

### In v1
- Single user (Benny), single private cloud deployment.
- Live capture from **Claude** and **GitHub Copilot** through MCP.
- **ChatGPT** via history import (live capture only if Benny's plan allows it — see §5.1 and Open question Q1).
- Historical import from export files of all three clients.
- Extraction into the categories in §6 **by the connected client's own model**, with source, time, confidence and extractor recorded. Clone Me validates; it does not run its own LLM for extraction or summaries.
- "Me summary" (S1), written by the client from Clone Me's facts, and task-relevant recall for clients (S2).
- Review, edit, delete, delete-all.
- Runs at **strictly $0/month** on free tiers (Benny's decision, 2026-12-03). The real cost moves to Benny's chat usage limits in each client.

### Not in v1 (later)
- Multiple users, sign-up, billing, team sharing (Phase 2).
- Packaging as a setup repo or hosted product (Phase 2).
- Decision twin with prediction scoring (P2, §9).
- Clients beyond the three named (Cursor, Gemini, etc.).
- Mobile apps. Browser extension capture.
- Sharing the profile with other people.

### 5.1 What each client can do today (verified 2026-12-03)

| Client | Live capture via MCP? | History import | Notes |
|---|---|---|---|
| **Claude** (claude.ai, Desktop, Code) | **Yes.** Remote MCP "custom connectors" are available on all plans; **Free allows one custom connector**. [1] | Yes, account data export. [2] | Confirmed. |
| **GitHub Copilot** (VS Code, Visual Studio, JetBrains, Xcode, Eclipse) | **Yes.** MCP servers (remote and local) are supported in Copilot Chat. Copilot Free, Pro, Pro+ are not subject to the org "MCP servers in Copilot" policy, which only applies to Business/Enterprise seats. [3] | Yes, VS Code can export chat sessions as JSON. [4] | Confirmed. Per the architecture, live capture only happens in agent mode. If Benny uses Copilot through an employer's Business/Enterprise seat, MCP may be **disabled by default** by policy. [3] |
| **ChatGPT** | **Depends on plan.** Full MCP (including write tools) is available to **Business and Enterprise/Edu** only, on web only. **Pro can connect custom MCP servers with read/fetch permissions only**, so it cannot *send* memories. [5][6] | Yes, data export from settings / Privacy Portal. [7] | Confirmed from OpenAI Help Center. On Free/Plus/Pro, v1 relies on import, and **Claude or Copilot extracts the ChatGPT history**, because ChatGPT on these plans cannot write back. |

**Product implication (inferred):** "automatic" capture means two things in v1:
1. **Live:** the connected assistant is instructed to send noteworthy moments
   as they happen. MCP tools are invoked by the model, so the server only sees
   what the assistant chooses to send — it does not receive full transcripts.
   Coverage will be imperfect; §8 measures it.
2. **Batch:** Benny uploads exported history, then asks Claude or Copilot to
   "process my backlog". This fills the gaps and is the only channel for
   ChatGPT on a personal plan.

In both cases the extracting model is the client's own (Claude, Copilot's
model, or ChatGPT on Business/Enterprise). This keeps v1 at $0 and uses models
that see the whole conversation. The trade-off is **inconsistency between
clients**, which Clone Me checks with one strict schema, required quotes,
server-side validation and per-client rejection rates (§8).

## 6. What gets captured

### v1 categories
| Category | Definition | Example |
|---|---|---|
| **Activity** | What Benny worked on with AI: project, task, outcome. Logged at the end of a task. Powers "what I've done". | "Designed the Clone Me PRD in Claude, Dec 2026." |
| **Preference** | How he likes things done. | "Wants facts verified and cited." |
| **Taste** | Aesthetic or stylistic leanings. | "Prefers minimal, consistent formatting." |
| **Value** | What he cares about underneath preferences. | "Values accuracy over speed." |
| **Decision** | A choice he made, the options and the stated reason. | "Chose cloud over local for reach across clients." |
| **Decision pattern** | A recurring way he decides, seen across several decisions. | "Picks the free option first, then pays only once it's proven." |
| **Skill signal** | Evidence of competence or struggle in an area. Feeds strengths/weaknesses. | "Repeatedly asks for help with X" / "Corrects the AI on Y." |
| **Context** | Stable facts that help an assistant: role, tools, projects. | "Uses GitHub Copilot in VS Code." |

### Each item must carry
- Statement (one sentence, in plain language)
- Category
- Source client, timestamp, and evidence (verbatim quote or conversation link)
- Extracted by: client and model
- Confidence (low / medium / high)
- Status (new / confirmed by owner / edited / superseded)

### Never captured by default
- Secrets: passwords, API keys, tokens, credentials (must be detected and dropped before storage).
- Full raw transcripts in live capture (only extracted items plus short evidence quotes).
- Sensitive categories until the owner opts in: health, finances, sexual orientation, religion, politics, information about other identifiable people. (See Q4.)

### Strengths and weaknesses — how they are produced
Strengths and weaknesses are **derived**, never stated as fact without evidence.
The client writes them, but Clone Me controls the evidence: it returns each
skill area with its evidence count, and only areas with at least **3 supporting
items from at least 2 separate conversations** are marked eligible as a strength
or weakness. Below that bar they are marked "emerging". Server instructions tell
clients to follow this marking and cite the items. (See Q3 on tone.)

## 7. Privacy and control requirements

| ID | Requirement |
|---|---|
| R1 | Only the owner can read or write the data. Every client connection is authenticated; unauthenticated requests are refused. |
| R2 | Data is encrypted in transit and at rest. |
| R3 | **Delete means delete:** removing an item also removes its evidence quote and anything derived only from it (e.g. a weakness that no longer meets the evidence bar). Removal reaches backups within a stated window (architecture to define). |
| R4 | Delete-all removes all items, evidence, imports and derived summaries. |
| R5 | Every item shows its source, so the owner can see *why* the system believes it. |
| R6 | Capture mode is configurable per client (automatic / ask first / off) and a global pause exists. |
| R7 | Clone Me adds no new AI provider for extraction: facts are extracted by the client Benny is already using, under that client's existing terms. Any service Clone Me itself uses on stored text (e.g. for search embeddings) is named, with its data-retention terms documented. |
| R7b | Clone Me re-checks every incoming item for secrets and excluded topics, and does not rely on the client to have filtered them. |
| R8 | Export of all data in an open format (e.g. JSON). |
| R9 | An audit log shows which client wrote or read what, and when. |

## 8. Success metrics (Phase 1)

Measured over a **4-week trial** of daily use by Benny.

| Metric | Target | How measured |
|---|---|---|
| **Summary accuracy** | ≥ 80% of statements in the "Me summary" rated "accurate" by Benny | Benny rates each statement accurate / partly / wrong |
| **Summary usefulness** | Benny rates it ≥ 4 / 5 for "this is me" | One rating per weekly summary |
| **Cross-client coverage** | Items captured from all 3 clients | Count by source |
| **Live capture recall** | ≥ 50% of the noteworthy moments Benny flags in a sampled conversation were captured live | Benny marks 5 conversations/week; compare |
| **Noise** | ≤ 20% of new items deleted or marked wrong | Delete/edit rate |
| **Extraction consistency** | Validation rejection rate ≤ 10% per client; no client's wrong-item rate more than 2× another's | Rejections and owner corrections, by extractor |
| **Effort** | ≤ 5 minutes/week of review needed to keep it accurate | Self-reported |
| **Recall helps** | In ≥ 3 sessions, an assistant used recalled context without being told | Benny notes examples |
| **Cost** | $0/month, strictly | Billing |
| **Usage-limit impact** | Benny does not hit a chat usage limit because of Clone Me during the trial | Self-reported |

## 9. Ambitious direction: the decision twin (P2)

Beyond memory, Clone Me could **predict what Benny would choose and explain
why**, and be scored against what he actually chose. This is what would make it
stand out from built-in assistant memories.

- **What it takes:** many recorded decisions with options and reasons (the
  Decision category starts collecting these in v1), a way to log the real
  outcome, and an evaluation loop.
- **Biggest risk:** too few decision examples to predict better than chance;
  people rarely state their reasons. v1 data will show whether this is viable.
- **Go/no-go:** after the 4-week trial, if ≥ 30 Decision items with stated
  reasons exist, prototype the twin; otherwise improve decision capture first.

## 10. Acceptance criteria (for the Tester)

Each is pass/fail. "Seeded" means using a scripted test conversation.

### Capture
- **AC-1** Claude is connected as a custom connector. In a seeded conversation where the user states a clear preference, a matching Preference item appears with source = Claude, a timestamp, and an evidence quote — without the user asking to save it.
- **AC-2** Same as AC-1 for GitHub Copilot Chat in VS Code.
- **AC-3** After uploading a ChatGPT data export and saying "process my backlog" in Claude, items appear with source = ChatGPT, extracted by = Claude, a timestamp, and evidence linking to the original conversation.
- **AC-4** Same as AC-3 for a Claude export and a VS Code Copilot chat JSON export, and the backlog can also be processed from Copilot.
- **AC-5** Re-importing the same export creates **no** duplicate items.
- **AC-6** With a client's capture set to **off**, a seeded preference in that client creates no item. With **ask first**, an item is created only after approval.
- **AC-7** A seeded conversation containing an API key and a password produces no stored item or evidence containing either value.
- **AC-8** A seeded health statement is not stored while the health category is opted out.

### Understanding
- **AC-9** Seeded "I prefer tabs" then later "I've switched to spaces": the current preference is spaces; the tabs item is kept as superseded with its date.
- **AC-10** Every stored item has all fields in §6 "Each item must carry", including extracted by.
- **AC-10b** An item sent with a missing quote, an unknown category, or an excluded topic is rejected with a reason and counted in that client's rejection rate.
- **AC-10c** The same preference sent from Claude and from Copilot is stored as one item with two pieces of evidence.

### Use
- **AC-11** Given a seeded dataset spanning all 3 clients, asking Claude and asking Copilot for the "Me summary" each produce four sections — Activity, Preferences, Strengths, Weaknesses — and every statement links to at least one item.
- **AC-12** Clone Me marks a skill area eligible as a strength or weakness only with 3+ supporting items from 2+ conversations, and the client-written summary presents only eligible areas as strengths or weaknesses.
- **AC-13** A client asking "what should I know for a database choice?" gets an answer drawn only from relevant items, in under 2 seconds at the 95th percentile on the seeded dataset.
- **AC-14** The summary can be filtered by client and by date range, and the filter is reflected in its content.

### Control and privacy
- **AC-15** Editing an item changes it everywhere it is used, including the next summary.
- **AC-16** Deleting an item removes it and its evidence; a strength that falls below the evidence bar disappears from the next summary.
- **AC-17** Delete-all leaves zero items, evidence, imports and summaries; a new summary is empty.
- **AC-18** A request with missing or wrong credentials is refused and logged; no data is returned.
- **AC-19** Export produces a file containing every item and its metadata.
- **AC-20** The audit log shows each client read/write from the test run.

## 11. Open questions for Benny

| # | Question | Why it matters | Default if no answer |
|---|---|---|---|
| Q1 | **Which ChatGPT plan do you use?** (Free / Plus / Pro / Business) | Only Business/Enterprise can write to an MCP server. Otherwise ChatGPT is import-only. | Assume personal plan → import-only. |
| Q2 | **Is your Copilot a personal plan or through an employer?** | Employer Business/Enterprise seats may have MCP disabled by policy. | Assume personal plan. |
| Q3 | **How blunt should "weaknesses" be?** Straight assessment, or framed as "growth areas"? | Affects trust and whether you'll keep using it. | Direct, evidence-backed, neutral wording. |
| Q4 | **Which sensitive categories, if any, should be captured?** | Privacy default. | All sensitive categories off. |
| Q5 | **How often do you want to import history?** Once at setup, or weekly? | ChatGPT freshness depends on it; exports are manual, and each backlog run uses your Claude/Copilot usage. | Once at setup, then weekly reminder. |
| Q6 | **Where do you want to read the summary?** Inside a chat, a web page, or a weekly email? | Shapes the Phase 1 interface. A web page or email needs a client to write the summary first. | Ask from any connected client; web page shows the underlying facts. |

## Sources

1. Anthropic, "Get started with custom connectors using remote MCP" — https://support.claude.com/en/articles/11175166-get-started-with-custom-connectors-using-remote-mcp (accessed 2026-12-03)
2. Anthropic, "Export your Claude data" — https://support.claude.com/en/articles/9450526-export-your-claude-data (accessed 2026-12-03; existence of export confirmed via search, format not yet inspected)
3. GitHub Docs, "Extending GitHub Copilot Chat with MCP servers" — https://docs.github.com/en/copilot/how-tos/provide-context/use-mcp-in-your-ide/extend-copilot-chat-with-mcp (accessed 2026-12-03)
4. VS Code Docs, "Save, sync, and query session history" — https://code.visualstudio.com/docs/agents/run/sessions/session-history (accessed 2026-12-03)
5. OpenAI Help Center, "Connecting custom MCP servers in ChatGPT" (Availability; FAQ "Are apps and full MCP beta available to Pro users?") — https://help.openai.com/en/articles/12584461 (accessed 2026-12-03)
6. OpenAI Developers, "Add custom MCP server" — https://developers.openai.com/api/docs/guides/custom-mcp-server (accessed 2026-12-03)
7. OpenAI Help Center, "Exporting your ChatGPT history and data" — https://help.openai.com/en/articles/7260999-how-can-i-export-my-data-from-chatgpt (accessed 2026-12-03)
