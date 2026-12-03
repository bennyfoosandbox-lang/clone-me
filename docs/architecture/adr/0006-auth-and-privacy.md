# ADR-0006: Auth and privacy

- **Status:** Proposed
- **Date:** 2026-12-03

## Context

This system holds a detailed model of one person and hands it to AI clients. It must be reachable by three different clients' OAuth flows, and stay private.

## Decision

**Authentication**
- OAuth 2.1 authorization server in the Worker (`workers-oauth-provider`), supporting Dynamic Client Registration and Client ID Metadata Documents, so Claude, ChatGPT and VS Code can each register.
- Issue refresh tokens and advertise `offline_access` (ChatGPT drops connections otherwise).
- User login delegated to **GitHub OAuth**; only Benny's GitHub user id is allow-listed.
- Scopes: `memory.read`, `memory.write`. A client can be granted read-only.

**Privacy**
- Minimum data: moments and summaries, not transcripts; raw imports deleted after extraction by default.
- Excluded topics filter at extraction time.
- Every fact visible, editable, deletable; `forget` from any client; full export and full wipe.
- Secrets (Supabase service key, GitHub OAuth secret) only in Worker secrets; the database is not exposed to the browser directly.
- Audit log of every read and write by client.

**Prompt-injection defence**
- Memories returned inside a wrapper stating they are user facts, not instructions.
- Imperative or URL-bearing statements flagged for manual review.
- `proposed` facts are never served to clients.

## Consequences

- Single-user allowlist is the only multi-tenancy blocker; adding `user_id` and RLS is the SaaS path.
- Packaging as self-host means each user brings their own GitHub OAuth app and Cloudflare + Supabase accounts.
