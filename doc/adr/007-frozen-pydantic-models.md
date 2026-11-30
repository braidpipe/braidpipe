# ADR-007: Frozen Pydantic Models as the Single Source of JSON Schema

- **Status:** Accepted
- **Date:** 2026-11-18
- **Decider(s):** Jorge Alegre Vilches
- **Applies from:** v0.1.0

## Context

I wanted IDE autocomplete for playbook YAML in VS Code and PyCharm without maintaining a hand-written JSON Schema. At the same time, I needed runtime validation to reject malformed playbooks before execution. Maintaining two sources of truth (Python code + JSON Schema) guarantees drift.

## Decision

Pydantic v2 models are the **single source of truth**. The `Playbook` model and its nested `ConnectorNode` models validate YAML at runtime. A CI script (`scripts/generate_schema.py`) exports these models to `schema/playbook_v1.json` during the build. The JSON Schema file is committed and tested with `jsonschema.validate` against example playbooks. Any drift between the Pydantic model and the committed schema is a build failure.

## Consequences

**Positive**
- **One change, one place:** Modifying the grammar requires editing only the Pydantic model. The schema regenerates automatically.
- **Runtime + static validation:** Users get IDE autocomplete (static) and engine validation (runtime) from the same definition.
- **CI enforcement:** The golden test (`test_example_yaml_is_valid`) blocks PRs that break the schema contract.

**Negative**
- **Pydantic v2 lock-in:** The project is tied to Pydantic's schema generation semantics. Upgrading to Pydantic v3 (if ever) requires regenerating and diffing the schema.
- **Complex union types:** Pydantic's JSON Schema export for discriminated unions and generic containers is verbose. We mitigate this by keeping the top-level grammar flat.

## Alternatives Considered

**Hand-written JSON Schema as source of truth (Rejected)**
Writing `schema/playbook_v1.json` by hand and validating against it at runtime. Rejected because it is error-prone and offers no native Python runtime validation. We would end up writing Pydantic models anyway.

**JSON Schema as source, Python dataclasses generated (Rejected)**
Using a schema-first toolchain to generate Python classes. Rejected because the generated code is usually ugly and limits our ability to add custom validators (`@model_validator`).

**No schema, runtime dict only (Rejected)**
Parsing YAML into plain dicts and validating manually. Rejected because it provides zero IDE support and shifts bugs from PR review to production.

## Notes

The schema is checked into version control despite being generated. This ensures that users who clone the repo can use IDE autocomplete without running the generation script. The CI job verifies that the committed file matches the generated output.