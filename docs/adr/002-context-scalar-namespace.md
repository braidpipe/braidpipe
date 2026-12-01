# ADR-002: Context Is a Run-Level Scalar Namespace

- **Status:** Accepted
- **Date:** 2026-11-15
- **Decider(s):** Jorge Alegre Vilches
- **Applies from:** v0.1.0

## Context

Workflow platforms typically offer a shared bag of variables that any step can read or write. In practice, these contexts become unbounded: a Splunk response with 50,000 rows gets parked in memory, a connector caches an entire API response, and the runtime eventually OOMs. I needed a namespace that could carry state between steps without becoming a memory leak.

## Decision

`BraidContext` is a dict-like object scoped to a single run. It guarantees O(1) memory complexity by contract:

- Scalars (int, float, bool, short str, datetime) are stored inline in RAM.
- Collections (list, dict, set) and values > 2 KB are transparently offloaded to the Spool (SQLite).
- Raw bytes are rejected at the boundary.
- Generators and iterators are rejected outright.

From the user’s perspective, `context["token"] = "abc"` and `context["rows"] = [...]` look identical. The engine decides where the data physically lives.

## Consequences

**Positive**
- **Predictable memory:** A Braid that processes one million rows consumes the same RAM as one that processes ten, assuming the stream is consumed incrementally.
- **Simple mental model:** Users treat context as a flat namespace. They do not manage memory manually.
- **Testable isolation:** Because context is reset per run, there is no pollution from previous executions.

**Negative**
- **Mutation is a foot-gun:** `x = context["rows"]` returns a snapshot. If the user mutates `x` and forgets to re-assign, the spool is untouched. This is identical to `os.environ` behavior, but it surprises first-time users.
- **Collection access has latency:** Reading a spooled list triggers SQLite deserialization. In a hot loop inside a statement, this can add overhead if the same key is accessed repeatedly. (Mitigated by caching within a statement instance.)

## Alternatives Considered

**Raw `dict` with no spill logic (Rejected)**
The naive approach used by many SOAR platforms. Rejected because it permits unbounded memory growth and provides no structural way to audit what is being stored.

**Pydantic `BaseModel` for context (Rejected)**
A strongly typed context schema. Rejected because playbook authors need the flexibility to add arbitrary keys for intermediate computations without declaring them upfront. We prefer a dict with guardrails over a rigid model.

**Redis-backed context (Rejected)**
Externalizing context to Redis so multiple Braids could share state. Rejected because it violates the zero-infrastructure constraint of the open-source CLI and introduces a network dependency for local execution.

## Notes

The Spool spill threshold (2 KB for strings) is not exposed to users. It may be tuned in future releases, but the contract—that collections live on disk—will not change.