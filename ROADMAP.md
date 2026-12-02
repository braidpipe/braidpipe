# Roadmap

> **Current:** v0.1.0 (Alpha)  
> **Guiding principle:** The grammar is the product. We ship small, stable releases.

---

## 0.1.0 — Genesis (Shipped)

**Connectors**
- **generator** — Synthetic records for testing the engine.
- **stdin** — Read JSON lines from console or piped input.
- **stdout** — Write JSON lines to console.

**Engine**
- Context with transparent SQLite spilling.
- Per-run events, checkpoints, and telemetry.
- Schema migrations.
- CLI: `init`, `run`.

---

## 0.2.0 — HTTP

**Connectors**
- **http** — Source and destination for REST APIs.
  - Bearer token and API key auth.
  - Pagination strategies (cursor, offset, link header).
  - Retries with exponential backoff.
  - Rate-limit awareness (per-extension concurrency).
  - JSON response path extraction and optional flattening.
  - `braidpipe apis list` / `show` commands.

**Statements**
- **http** — Mid-stream API enrichment (RAG lookups, embedding calls).

**CLI**
- **validate** — Static playbook validation without execution.

---

## 0.2.1 — HTTP Streaming

- `--follow` mode for long-running sources (CDC, SSE, polling loops).
- Built-in provider presets for common APIs (Google Ads, Stripe, OpenRouter, Qdrant).

---

## 0.3.X — Enrichment & Grammar Expansion

**Statements**
- **filter** — Row filtering with formula expressions. 
- **derive** — Formula-based computed columns.
- **select** / **rename** — Column projection and aliasing.
- **join** — Merge multiple sources into one stream.
- **group_by** — Grouped aggregations.
- **sort** — Record ordering.
- **cases** — Conditional value mapping.
- **format** — Template-based document generation.
- **cast** — Type coercion.

---

## 0.4.0 — SQL Connector

- SQL connector (PostgreSQL, Oracle, MsSQL, MySQL via SQLAlchemy).

---

