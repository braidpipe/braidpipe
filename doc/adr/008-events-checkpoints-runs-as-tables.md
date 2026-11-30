# ADR-008: Events, Runs, Checkpoints as Separate Tables

- **Status:** Accepted
- **Date:** 2026-11-17
- **Decider(s):** Jorge Alegre Vilches
- **Applies from:** v0.1.0

## Context

I needed telemetry for a Braid that answered three questions without ambiguity: (1) Did the run succeed? (2) What happened during execution? (3) If I restart, where do I resume? A single "log" table would force these concerns together and make queries inefficient.

## Decision

SQLite uses four distinct tables with separate responsibilities:

- **`runs`**: One row per execution. Captures start time, end time, status, and high-level stats.
- **`events`**: Structured log stream. One row per notable occurrence (fetch start, push complete, error).
- **`checkpoints`**: Source-specific resume state (e.g., last LSN, next cursor token, offset).
- **`spool`**: Temporary inter-step data (see ADR-003).

This separation enables the **"never lose trail"** reliability model: events show what happened, checkpoints show where to resume, and runs show whether the overall braid succeeded.

## Consequences

**Positive**
- **Query clarity:** Asking "show me all failed runs in the last hour" touches only `runs`. Asking "why did this run fail?" joins `runs` and `events`.
- **Checkpoint isolation:** A source can checkpoint independently of the destination. In v0.2.0, HTTP pagination uses `checkpoints` while the destination may be stateless.
- **Migration safety:** Schema changes to `events` (adding a column) do not affect `checkpoints` or require reprocessing historical resume data.

**Negative**
- **Cross-table joins:** Reconstructing a full execution trace requires joining `runs` → `events` → `checkpoints`. This is acceptable for offline debugging but not for real-time dashboards. (Addressed by the future SaaS control plane aggregating into OLAP.)

## Alternatives Considered

**Single `activity` table with JSON blobs (Rejected)**
One table where each row has a `type` column and a `payload` JSON blob. Rejected because it defeats SQLite's type system, makes indexing impossible, and turns every query into a JSON path expression.

**Log files only (Rejected)**
Appending structured JSON lines to `.braidpipe/run.log`. Rejected because logs are not queryable without external tooling (grep, jq). SQLite lets us ask questions with SQL.

**No checkpoint table; store resume state in run-level JSON (Rejected)**
Putting `last_offset` inside the `runs` table. Rejected because it couples mutable resume state to immutable run metadata. A run may have multiple source checkpoints, each with its own key.

## Notes

In v0.2.0, checkpoints will become **per-step** rather than per-run. The table schema (run_id, step, key, value) already supports this; only the engine's write frequency changes.