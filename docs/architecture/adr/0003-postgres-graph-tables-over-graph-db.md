# ADR-0003: Store the graph in Postgres (graph tables + pgvector), not a graph database

- **Status:** Proposed
- **Date:** 2026-12-03

## Context

We need a knowledge graph (typed nodes and edges, versioned over time), vector search for deduplication and recall, a review queue, and audit logs — on a free tier.

## Decision

Use **Supabase Postgres (Free: 500 MB)** with `nodes`, `edges`, `evidence` and `episodes` tables and **pgvector** for embeddings. Traversals use recursive CTEs. Schema in [architecture §4](../README.md#4-data-model).

## Alternatives considered

| Option | Why not (for v1) |
|---|---|
| Neo4j AuraDB Free | Free tier caps at 200k nodes / 400k relationships; a second service for vectors, auth and queue; Cypher adds a skill dependency. |
| Postgres + Apache AGE | Not available on Supabase's managed Postgres (Likely); more ops. |
| Cloudflare D1 + Vectorize | Keeps everything on one vendor, but SQLite with a separate vector index makes hybrid queries and consistency harder. Worth revisiting if Supabase's free pausing becomes a problem. |

## Consequences

- One database for everything; easy export (`pg_dump`) and easy RLS for multi-tenant later.
- Estimated year-one size is well under 500 MB (Likely: text facts plus 768-dim vectors for < 50k nodes ≈ 150–200 MB).
- **Revisit when** traversals deeper than 3 hops become common, or node count passes ~500k.
