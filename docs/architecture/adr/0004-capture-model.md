# ADR-0004: Capture model — automatic client-side moments, plus export import

- **Status:** Proposed
- **Date:** 2026-12-03

## Context

Benny: "User shouldn't need to decide, but we should allow configuration." Two pure options exist: the client decides what to send (cheap, may miss things), or the client sends whole transcripts for the server to mine (richer, heavier on privacy and cost). No client today offers a hook that streams every turn to an MCP server.

## Decision

Combine three paths:

1. **Automatic moments (default).** Server instructions tell the client's model to extract typed facts and call `remember` on preferences, corrections and reasoned decisions, and `log_session` at task end. Benny does nothing. Extraction happens in the client (ADR-0005).
2. **Export import.** Benny uploads ChatGPT, Claude and VS Code chat exports; the server chunks them, and a client model mines them when Benny asks it to process the backlog. Covers ChatGPT on personal plans and back-fills history.
3. **Explicit.** "Remember that I…" works in any client.

Configuration (in `settings`):

| Setting | Values | Default |
|---|---|---|
| `capture.mode` | `auto` · `review` (everything waits for approval) · `off` | `auto` |
| `capture.auto_approve_confidence` | 0–1 | 0.9 (see ADR-0005) |
| `capture.clients` | per-client on/off | all on |
| `capture.excluded_topics` | list | health, finances, third-party personal data |
| `import.keep_raw` | bool | false |

## Consequences

- Real-time capture quality depends on model compliance; we will measure it (episodes per active day per client) in week one.
- Imports are the richest source for "what have I done" and strengths/weaknesses, so v1 relies on them more than on live capture.
- Copilot captures only in agent mode.
