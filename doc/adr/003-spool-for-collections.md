# ADR-003: Spool for Collections, Routed Out of Context

- **Status:** Accepted
- **Date:** 2026-11-16
- **Decider(s):** Jorge Alegre Vilches
- **Applies from:** v0.1.0

## Context

ADR-002 established that collections must not live in the in-memory context. I needed a concrete mechanism to store them temporarily during a Braid run: after the source fetches a lookup table, before a join consumes it, or when an intermediate step materializes a window of records. The solution had to be local, zero-config, and cleaned up automatically.

## Decision

The **Spool** is a per-Braid SQLite database (`.braidpipe/spool.db`) that acts as a temporary scratchpad. It is keyed by `(run_id, key)` and stores JSON-serialized collections or raw BLOBs. Context automatically routes large values to the Spool via the `_SpoolRef` marker pattern.

## Consequences

**Positive**
- **Transparent to users:** The spill happens automatically. Users write `context["users"] = data` without knowing about SQLite.
- **Crash-safe:** If a Braid dies mid-run, the spool data is isolated by `run_id` and can be inspected for debugging.
- **No infrastructure:** SQLite is in the Python standard library. No server, no port, no credentials.

**Negative**
- **Serialization cost:** Every collection write triggers `json.dumps` and every read triggers `json.loads`. For micro-batched streaming (the default), this cost is amortized across thousands of records.
- **Not shared across Braids:** By design, the Spool is local to one Braid directory. Two Braids cannot read each other’s Spool without filesystem access. (Mitigated by the future SaaS control plane, not the OSS engine.)

## Alternatives Considered

**In-memory LRU cache (Rejected)**
A bounded cache inside the Python process. Rejected because it still consumes RAM and offers no visibility into what is cached versus what has been evicted.

**Per-run JSON files on disk (Rejected)**
Writing `.json` files to `.braidpipe/`. Rejected because it lacks indexing, ACID guarantees, and cleanup semantics. SQLite provides all three with the same dependency footprint (zero).

**Shared PostgreSQL temp schema (Rejected)**
A central Postgres table for temporary data. Rejected because it requires network connectivity, schema management, and operational expertise antithetical to the lightweight CLI goal.

## Notes

The Spool is explicitly **not** a message queue or persistent store. It is truncated after a clean run and is not guaranteed to survive past the process lifetime. Do not use it for cross-process communication.