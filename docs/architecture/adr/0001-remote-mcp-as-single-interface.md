# ADR-0001: Remote MCP as the single client interface

- **Status:** Proposed
- **Date:** 2026-12-03

## Context

Clone Me must work with Claude, GitHub Copilot and ChatGPT. All three can now connect to a remote MCP server over HTTPS (see [architecture §2](../README.md#2-can-each-client-connect-today)). Building a separate integration per client (browser extension, custom GPT action, VS Code extension) would triple the surface.

## Decision

Expose one **remote MCP server over Streamable HTTP** (SSE kept only if a client requires it), protected by OAuth 2.1. Tools: `remember`, `log_session`, `recall`, `get_profile`, `summarize_activity`, `forget`. Read tools carry `readOnlyHint: true` so clients that only allow read tools (ChatGPT Pro) can still use them.

The server's MCP `instructions` field carries the capture policy (when to call `remember`, `log_session`, `get_profile`), keeping the first 512 characters self-contained.

## Alternatives considered

| Option | Why not |
|---|---|
| Browser extension that scrapes chat pages | Breaks on every UI change; doesn't cover VS Code; privacy-heavy. |
| Per-client native integrations (Custom GPT actions, VS Code extension) | Three codebases; Custom GPTs don't apply inside normal ChatGPT chats. |
| Local stdio MCP server | Claude's custom connectors and ChatGPT call from their own cloud, so local servers aren't reachable without tunnels. |

## Consequences

- One contract to build and test.
- Capture quality depends on each client's model choosing to call `remember` (biggest risk, see architecture §8).
- ChatGPT on personal plans gets read tools only; capture there falls back to export import (ADR-0004).
