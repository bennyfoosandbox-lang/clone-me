# ADR-0005: LLM extraction with Claude Haiku 5.5 (batch), synthesis with Claude Sonnet 5.5

- **Status:** Proposed — **cost choice pending Benny**
- **Date:** 2026-12-03

## Context

Episodes must become typed facts (preference, taste, value, decision pattern, decision, skill) with confidence and a supporting quote, and the profile must be re-synthesized periodically. This is not latency-sensitive.

## Decision

- **Extraction:** Claude Haiku 5.5 ($0.10 / $0.50 per M tokens) through the **Message Batches API** (50% discount), with structured output so every candidate matches a JSON schema.
- **Weekly synthesis** (profile, strengths, weaknesses, activity summary): Claude Sonnet 5.5 ($2 / $10 per M tokens).
- **Embeddings:** Cloudflare Workers AI embedding model if its free allocation covers us (Uncertain), otherwise Postgres full-text search only until needed.

Estimated cost ≈ $1–2/month at 50 episodes/day (architecture §7).

## Alternatives considered

| Option | Trade-off |
|---|---|
| Strict $0: open model on Workers AI free allocation | Free, but weaker at clean, well-typed fact extraction; more review burden. |
| Do extraction inside the client's own model at capture time | Free for us, but quality varies per client and burns the user's chat context. |
| Larger model for extraction | Better recall on subtle decision reasoning; ~20× the cost. Try on a sample if Haiku misses patterns. |

## Consequences

- The only recurring non-free cost in v1, and it is small. Needs an Anthropic API key stored as a Worker secret.
- Extraction prompts and schema are versioned; because episodes are immutable, we can re-extract everything when prompts improve.
