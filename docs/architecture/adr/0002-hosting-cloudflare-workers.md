# ADR-0002: Host the MCP server and OAuth on Cloudflare Workers (free)

- **Status:** Proposed
- **Date:** 2026-12-03

## Context

Benny wants cloud hosting, free if possible. The endpoint must be public HTTPS on port 443 (Claude requires it) and must run an OAuth 2.1 authorization server that Claude, ChatGPT and VS Code can register with.

## Decision

Run the MCP server, OAuth provider, importer and review UI as one **Cloudflare Worker** on the Workers Free plan, using Cloudflare's `agents` MCP tooling and `workers-oauth-provider` (1.x released 2026-10-01). Background extraction runs as a Worker **cron trigger**.

## Alternatives considered

| Option | Pros | Cons |
|---|---|---|
| **Cloudflare Workers** (chosen) | 100,000 requests/day free; maintained OAuth provider library for MCP; global HTTPS; no cold-start sleeps. | Low per-request CPU budget on Free (Likely 10 ms); not Node — some libraries need care. |
| Supabase Edge Functions | Same vendor as the database. | No ready-made MCP OAuth provider (Uncertain whether Supabase Auth now covers it); more to build. |
| Vercel / Render / Fly free tiers | Familiar Node runtime. | Free tiers sleep or have changed terms often; OAuth provider still to build. |

## Consequences

- No LLM call in the request path; all heavy work goes to cron, which keeps request CPU tiny.
- Paid upgrade if needed: Workers Paid ($5/month, Likely) removes the CPU concern.
- Self-host packaging later: `wrangler deploy` plus a Supabase project is a short setup guide.
