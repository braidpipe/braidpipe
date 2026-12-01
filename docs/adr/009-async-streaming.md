# ADR-009: Async Streaming End to End; Records Are Yielded, Never Held

- **Status:** Accepted
- **Date:** 2026-11-16
- **Decider(s):** Jorge Alegre Vilches
- **Applies from:** v0.1.0

## Context

Traditional ETL frameworks often materialize entire datasets between steps: read all rows into a list, pass the list to the transform function, collect results into another list, then bulk-insert to the destination. This works for small data but collapses under memory pressure at scale. I needed a model where the engine could process millions of records on a single VM with flat memory.

## Decision

The Braidpipe engine is **streaming-first**. Every component communicates via `AsyncIterator[dict[str, Any]]`:

- Sources `yield` records as they arrive from the network or disk.
- Statements consume the iterator, transform, and `yield` new records.
- Destinations consume the iterator and write records as they arrive.

There is no `list(records)` anywhere in the hot path. The only permitted materialization points are:
1. Micro-batches inside Polars statements (configurable window size, default 1,000 rows).
2. Spool tables for inter-step lookups (ADR-003).

## Consequences

**Positive**
- **Constant memory:** Memory usage is proportional to the batch window size, not the total dataset size.
- **Low latency:** The destination receives the first record before the source has finished fetching the last.
- **Backpressure:** If the destination is slower than the source, the async generator naturally pauses the upstream fetch.

**Negative**
- **Global operations require materialization:** Sorting, grouping, and deduplication need to see the full stream. These statements temporarily accumulate records into a Polars DataFrame. Users must be aware that a `group_by` statement changes the memory profile.
- **Debugging complexity:** You cannot simply inspect `records[42]` in a debugger. You must attach to the async stream or inspect the event log.

## Alternatives Considered

**Batch processing with lists (Rejected)**
Loading each step’s full output into a Python `list`. Rejected because it is the exact OOM pattern we are trying to escape.

**Pandas DataFrames passed between steps (Rejected)**
Serializing and deserializing Pandas DataFrames between every step. Rejected because Pandas is not async-native and carries heavy serialization overhead.

**Threading with bounded queues (Rejected)**
Using `queue.Queue` between threaded producer/consumer stages. Rejected because it reintroduces the GIL contention problem and complicates backpressure management compared to native `asyncio`.

## Notes

This decision is enforced by the type system. The `SourceExtension.fetch()` abstract method returns `AsyncIterator[dict]`. A source that attempts to `return [...]` fails mypy and runtime checks. The engine itself does not buffer; if a destination is absent, records are consumed and dropped.