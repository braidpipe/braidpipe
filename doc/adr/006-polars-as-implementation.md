# ADR-006: Polars Is an Implementation Detail, Not the Grammar

- **Status:** Accepted
- **Date:** 2026-11-14
- **Decider(s):** Jorge Alegre Vilches
- **Applies from:** v0.1.0

## Context

I chose Polars as the DataFrame engine for transformations because it is fast, memory-efficient, and releases the GIL. However, I wanted to avoid a situation where the YAML grammar leaks Polars-specific syntax (e.g., `pl.col("x")`, `pl.lit(5)`, `.over()` windows) into user-facing playbooks. The grammar must outlive the backend.

## Decision

The YAML grammar is backend-agnostic. Statements use generic names (`filter`, `derive`, `group_by`) and generic formula syntax. Polars is used under the hood to execute these statements, but a user reading a playbook does not need to know Polars exists. We reserve the right to swap to DuckDB, DataFusion, or a future engine without breaking existing playbooks.

## Consequences

**Positive**
- **Grammar longevity:** A playbook written in 2026 should run in 2028 even if the engine underneath changes.
- **Broader hiring pool:** Contributors do not need Polars expertise to design new statements; they only need to understand the abstract operation.
- **Simpler mental model:** Users reason about "filtering rows" and "joining tables," not about lazy frames and streaming execution.

**Negative**
- **Feature lag:** Cutting-edge Polars features may be inaccessible until we design a grammar abstraction for them. For example, Polars rolling windows are powerful but do not yet have a YAML equivalent in Braidpipe.
- **Indirection cost:** Mapping generic grammar to Polars expressions requires an AST translation layer (`FormulaParser`). This adds code complexity and a small runtime overhead.

## Alternatives Considered

**Expose Polars expressions directly in YAML (Rejected)**
Allowing `expression: 'pl.col("x").shift().rolling_mean(window_size=3)'` in playbooks. Rejected because it couples the grammar to Polars API versions and alienates non-Polars users.

**Use Pandas as the engine (Rejected)**
Pandas is ubiquitous but slow and memory-hungry for streaming workloads. Rejected because it would undermine the "lightweight" positioning.

**Use SQL directly as the grammar (Rejected)**
Embedding SQL strings inside YAML: `query: "SELECT * FROM stream WHERE x > 5"`. Rejected because parsing and validating SQL is harder than parsing a restricted formula AST, and it introduces injection risks.

## Notes

The `FormulaParser` class is the critical bridge. It must be strict and whitelisted. If users need an operation not yet covered by the grammar, the correct response is "add a statement type" or "use a sidecar," not "leak Polars syntax."