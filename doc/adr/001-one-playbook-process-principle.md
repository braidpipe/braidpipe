# ADR-001: One Playbook = One Process

- **Status:** Accepted
- **Date:** 2026-11-30
- **Decider(s):** Jorge Alegre Vilches
- **Applies from:** v0.1.0

## Context

Traditional workflow platforms run multiple playbooks inside a single monolithic process or worker pool. In my experience with SOAR and RPA platforms, this creates a critical reliability problem: when the platform stalls—due to memory pressure, a hung connection, or a poisoned message—every playbook stops. Recovery requires restarting the entire engine and manually identifying which flows were mid-flight.

I needed a different model. The question was: how can I decentralize execution so that a failure in one data flow cannot cascade to others?

## Decision

A Braid is defined as a single OS process that executes one playbook. The contract is strict:

- One YAML playbook
- One isolated process
- One SQLite state directory (`.braidpipe/`)
- One environment file (`.env`)

There is no shared daemon, no worker pool, and no central scheduler. Braids are launched by the operating system's own scheduler (e.g., cron, systemd timers, or Kubernetes CronJobs) and exit cleanly when the playbook completes.

## Consequences

**Positive**
- **Fault isolation:** A stalled or crashed Braid affects only that playbook. Other Braids continue unaffected.
- **Operational simplicity:** No Redis, PostgreSQL, or application server is required to coordinate execution. The only infrastructure is the target machine's cron or scheduler.
- **Predictable resources:** Each Braid consumes only the memory and CPU it needs for its own pipeline. There is no hidden contention from neighboring workflows.
- **Transparent deployment:** A Braid is a folder. It can be moved, version-controlled, or archived as a single unit.

**Negative**
- **No central observability:** Each Braid maintains its own event log and checkpoint. Users must inspect per-Braid directories rather than a unified dashboard. (Mitigated by local SQLite and future SaaS aggregation.)
- **Cron limitations:** Standard cron has practical limits on the number of scheduled entries and minimum resolution (one minute). High-frequency or event-driven triggers require an external scheduler or the future managed cloud tier.
- **Cold-start latency:** Each invocation initializes Python and extensions from scratch. This is acceptable for batch and sync workloads but suboptimal for sub-second streaming latency. (Addressed by `--follow` mode for long-running streams.)

## Alternatives Considered

**Shared-process worker pool (Rejected)**
A central daemon hosts multiple playbook threads or coroutines. Rejected because it reintroduces the exact coupling problem observed in existing platforms: a failure or resource leak in one playbook compromises the entire runtime.

**Redis-backed queue with workers (Rejected)**
A lightweight queue (e.g., ARQ, Celery) with multiple worker processes. Rejected because it requires infrastructure (Redis) and operational complexity that contradicts the goal of a zero-dependency CLI tool. It also obscures failure isolation behind a queue abstraction.

**Platform-as-a-Service model (Deferred)**
A hosted control plane that schedules and monitors Braids. This is explicitly deferred to the SaaS phase. The open-source engine must remain self-contained and runnable on a bare VM or laptop without external coordination.

## Notes

This decision is foundational. It dictates the shape of the CLI (`braidpipe run` as a one-shot command), the telemetry model (local SQLite per Braid), and the upgrade path to cloud (the SaaS does not replace the engine; it wraps and observes it).