# ADR-0005: Free LLM extraction on Cloudflare Workers AI

- **Status:** Accepted. Benny chose strict $0 on 2026-12-03.
- **Date:** 2026-12-03

## Context

Episodes must become typed facts (preference, taste, value, decision pattern, decision, skill) with confidence and a supporting quote, and the profile must be re-synthesized periodically. This is not latency-sensitive. Benny's constraint is **strictly $0 per month**.

Workers AI includes **10,000 Neurons per day free** on the Workers Free plan. On Workers Free, usage over that limit fails with an error instead of being billed, so there is no risk of a surprise charge [1].

## Decision

| Job | Model (Workers AI) | Neurons per M tokens, input / output [1] | Daily load (est.) | Neurons/day |
|---|---|---|---|---|
| Extraction | `@cf/openai/gpt-oss-120b` | 31,818 / 68,182 | 100k in + 25k out | ≈ 4,900 |
| Weekly synthesis (profile, strengths, weaknesses) | `@cf/openai/gpt-oss-120b` | same | 50k in + 5k out, once a week | ≈ 1,900 on that day |
| Embeddings | `@cf/google/embeddinggemma-2` | 154 / — | ~100k tokens | ≈ 15 |
| Cheaper fallback for bulk import | `@cf/google/gemma-4-26b-a4b-it` | 9,091 / 27,273 | as budget allows | — |

The daily estimate (50 episodes × ~2,000 tokens in, ~500 out) is **Likely**, not measured. It uses about half the free allowance. The rest is headroom for imports.

**Budget guard.** The extractor tracks Neurons spent per UTC day in Postgres. It stops at 9,000 and leaves unprocessed episodes for the next day. Live capture goes first and import back-fill gets what is left.

**Quality guard.** Output uses a JSON schema. Invalid or low-confidence candidates go to `proposed` for review and are never auto-approved. `capture.auto_approve_confidence` defaults to **0.9** instead of 0.8 to make up for the weaker model.

## Alternatives considered

| Option | Trade-off |
|---|---|
| Claude Haiku 5.5 via the Batch API (≈ $1–2/month) | Cleaner extraction and less review. Rejected because the constraint is strict $0. Switching later is a single config change, since the extractor sits behind a `ModelProvider` interface. |
| Extraction inside the client's own model at capture time | Also $0, but quality varies by client and it uses up the user's chat context. Kept as an option: `remember` already accepts pre-typed `kind`. |
| Smaller models only (gemma-4-26b, qwen3-30b-a3b) | About 3× cheaper in Neurons, but weaker at typed extraction. Used only for bulk import. |

## Consequences

- **Import back-fill is slow.** A large export (for example ~10M tokens of ChatGPT history, **Likely** for two years of heavy use) needs roughly 300k+ Neurons. At ~5,000 spare Neurons a day, that takes weeks to fully mine. Mitigations: process newest conversations first, skip assistant-only turns, and use the gemma fallback for imports. Benny sees import progress in the review UI.
- **More review work** than with a frontier model. Week-one metric: share of proposed facts Benny rejects. If it is over ~30%, revisit this ADR.
- Model IDs on Workers AI change often. The model name lives in config, and extraction prompts and schema are versioned. Episodes are immutable, so everything can be re-extracted when we switch models.

## Sources

1. Cloudflare Docs, "Workers AI pricing" (free allocation, per-model Neuron rates) — https://developers.cloudflare.com/workers-ai/platform/pricing/
