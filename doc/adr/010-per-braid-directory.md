# ADR-010: Per-Braid Directory as the Unit of Deployment

- **Status:** Accepted
- **Date:** 2026-11-19
- **Decider(s):** Jorge Alegre Vilches
- **Applies from:** v0.1.0

## Context

When designing how users would create, run, and move playbooks, I considered two extremes: a system-wide installation with a central database (like Jenkins or Airflow), and a completely scattered model where playbooks and state lived in random locations. I needed a structure that was self-contained enough to be portable, yet discoverable enough to be manageable.

## Decision

A **Braid** is deployed as a single directory. By default, `braidpipe init` creates this directory inside `~/braids/<name>/`, though the user may specify any path. Each directory is self-contained and carries everything the Braid needs:

- `playbook.yml` — the declarative flow
- `.braidpipe/` — runtime state (SQLite databases, checkpoints, JSON state)
- `.env` — secrets and environment variables
- `resources/` — SQL files, payload templates, reference data

There is no global registry of braids. The engine resolves the braid root from the playbook path at runtime. Deleting the directory deletes the braid, its history, and its state.

## Consequences

**Positive**
- **Atomic portability:** A braid can be zipped, `rsync`ed, or committed to Git as a single unit. Moving a workflow between laptops or servers means copying one folder.
- **Fault isolation:** One braid cannot corrupt another's SQLite or checkpoint files because there is no shared filesystem space.
- **Git-friendly:** The user tracks `playbook.yml` and `resources/` in version control while `.gitignore` excludes `.braidpipe/` and `.env`.
- **Operational clarity:** When a braid fails, an operator knows exactly which folder to inspect. There is no central log to grep through.

**Negative**
- **No global dashboard:** Because each braid is isolated, there is no built-in way to see "all braids across the machine" without filesystem traversal. (Mitigated by the future SaaS control plane, not the OSS CLI.)
- **Resource duplication:** If ten braids connect to the same PostgreSQL database, each braid repeats the connection config in its own YAML or `.env`. (Mitigated by the future `~/.braidpipe/profiles.yaml` shared presets.)
- **Disk sprawl:** Each braid carries its own SQLite files. In a host running hundreds of braids, this creates many small files rather than one centralized database. (Accepted trade-off for isolation.)

## Alternatives Considered

**System-wide registry with central database (Rejected)**
A single `~/.braidpipe/` directory managing all braids via a master SQLite database. Rejected because it reintroduces the monolithic failure mode: if the central database corrupts, every braid loses telemetry and checkpoints.

**Flat file anywhere, no convention (Rejected)**
Allowing users to run `braidpipe run /tmp/whatever.yml` with state written to `~/.braidpipe/runs/`. Rejected because it separates the playbook from its state, making debugging and migration painful. "Where is the database for this playbook?" becomes unanswerable.

**Container-per-braid (Deferred)**
Running each braid inside its own Docker container. This is a valid production deployment pattern but deferred to the SaaS/Enterprise tier. The OSS CLI must work on a bare VM or laptop without Docker.

## Notes

The `~/braids/` convention is not enforced by the engine. It is the default provided by `braidpipe init` to reduce decision fatigue. Power users may organize braids in `~/work/`, `/opt/braids/`, or project-specific directories. The engine only requires that the playbook path resolves to a directory containing `.braidpipe/`.