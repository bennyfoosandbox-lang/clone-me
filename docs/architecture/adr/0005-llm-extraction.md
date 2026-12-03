# ADR-0005: Extraction by the client's own model

- **Status:** Accepted. Benny chose strict $0 and asked for client-side extraction on 2026-12-03.
- **Date:** 2026-12-03
- **Supersedes:** the earlier server-side Workers AI design in this ADR (kept below as the fallback).

## Context

Episodes must become typed facts (preference, taste, value, decision pattern, decision, skill) with confidence and a supporting quote, and the profile must be synthesized. Benny's constraints are **strictly $0/month**, and his request: *"When I use Claude, it will be processed by Claude, likewise for OpenAI."*

The client models (Claude, GPT, Copilot's model) are frontier models Benny already pays for. They also have the full conversation in context, which the server never sees. So they are both the cheapest and the best-informed extractors available.

## Decision

1. **Live extraction in the client.** `remember(facts[])` takes already-typed facts: `{type, statement, topic, confidence, quote, reason?}`. The tool's JSON schema and field descriptions act as the extraction prompt. The MCP server `instructions` say when to call it.
2. **Synthesis in the client.** `get_profile` and `summarize_activity` return structured facts with evidence counts and sources. The calling model writes the summary, including strengths and weaknesses.
3. **Backlog in the client.** Uploaded exports are chunked server-side (no LLM). Benny says "process my backlog" in any write-capable client, and it loops `next_import_batch` → extract → `submit_import_facts`.
4. **Server stays LLM-free except embeddings.** It validates schema, drops excluded topics, embeds with Workers AI `embeddinggemma-2` (≈ 15 Neurons/day of the 10,000 free [1]), merges duplicates and flags contradictions.
5. **Provenance.** `evidence.extracted_by` stores client + model (for example `claude/claude-opus-5-5`, `chatgpt/gpt-…`) so we can compare extraction quality per client.

## What this means per client

| Client | Live extraction | Processes backlog | Notes |
|---|---|---|---|
| Claude | Yes | Yes, any export (including ChatGPT's) | Best fit. Free plan: one custom connector. |
| Copilot (VS Code, agent mode) | Yes | Yes | Coding-session context, good for skills and decision patterns. |
| ChatGPT Business / Enterprise | Yes | Yes | |
| ChatGPT Plus / Pro | **No**, because write tools aren't allowed on these plans | No | ChatGPT conversations come in by export, and **Claude or Copilot extracts them**. So "processed by OpenAI" isn't possible for ChatGPT on a personal plan. |

## Alternatives considered

| Option | Trade-off |
|---|---|
| Server-side, Workers AI `gpt-oss-120b` (previous design) | Consistent single extractor and works without any client, but a weaker model with no conversation context, and imports take weeks on the 10,000 Neurons/day free allowance. **Kept as fallback** behind the same `ModelProvider` interface. |
| Server-side Claude Haiku 5.5 via the Batch API | Best consistency, but ≈ $1–2/month, which breaks the $0 constraint. |
| Client sends raw text, server extracts | Needs a server LLM, so back to the two options above. |

## Consequences

- **$0 with the strongest models available.** The cost moves to Benny's chat usage limits: each `remember` adds a few hundred tokens (Likely), and backlog runs use many messages.
- **Inconsistency across clients** is the main new risk. Mitigations: one strict schema with definitions, a required verbatim quote, server re-validation, per-client rejection-rate tracking, and merging by embedding so the same fact from two clients becomes one node with two pieces of evidence.
- **Capture is opportunistic.** If a model forgets to call `remember`, nothing is extracted from that conversation. `log_session` at task end and export back-fill are the safety nets.
- **Better privacy.** No extra LLM provider sees Benny's data.
- **Auto-approve** stays at confidence ≥ 0.9 until per-client rejection rates are known.

## Sources

1. Cloudflare Docs, "Workers AI pricing" (10,000 free Neurons/day; per-model rates) — https://developers.cloudflare.com/workers-ai/platform/pricing/
2. OpenAI Help, "Connecting custom MCP servers in ChatGPT" (write tools on Business/Enterprise/Edu only; Pro read/fetch only) — https://help.openai.com/en/articles/12584461
