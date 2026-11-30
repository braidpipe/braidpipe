# ADR-005: Declarative Statements Only — No Embedded Python, No Eval/Exec

- **Status:** Accepted
- **Date:** 2026-11-12
- **Decider(s):** Jorge Alegre Vilches
- **Applies from:** v0.1.0

## Context

Most workflow platforms (SOAR, RPA, low-code tools) eventually allow users to embed Python, JavaScript, or shell scripts inside the visual graph. This begins as a convenience and ends as unmaintainable complexity: hundreds of opaque script boxes, untestable in isolation, versioned opaquely, and impossible to reason about without executing the entire workflow. I wanted Braidpipe to remain readable and safe.

## Decision

Braidpipe playbooks contain **declarative statements only**. There is no `script:` block, no `exec:`, no `eval:`, and no Jinja2 expression that evaluates arbitrary Python. The grammar permits:

- Column references (`col("price")`)
- Literals and arithmetic (`price * qty + tax`)
- Whitelisted functions (`abs`, `round`, `sqrt`)
- Boolean logic (`&`, `|`, `~`, `in`)

Complex business logic (token refresh, proprietary algorithms, ML inference) must live in an external service called via the HTTP connector or HTTP statement.

## Consequences

**Positive**
- **Version-controllable:** A playbook diff is meaningful. Reviewers can approve or reject changes without running the code.
- **Polyglot-friendly:** A data analyst who knows SQL can read a Braidpipe playbook. A Python engineer can trust it will not execute unexpected code.
- **Sandbox-safe:** No arbitrary code execution means safe to run in CI/CD and managed environments.

**Negative**
- **Escape hatches are external:** When users hit the limits of the grammar, they must deploy a FastAPI sidecar or similar service. This adds operational overhead compared to pasting a script into a workflow box.
- **Learning curve for imperative programmers:** Engineers accustomed to "just write a for loop" must learn to express logic as dataflow. This is intentional but initially frustrating.

## Alternatives Considered

**Jinja2 templates with Python expressions (Rejected)**
Allowing `{{ some_python_function(data) }}` in YAML values. Rejected because Jinja2 is too powerful; it permits attribute access, method calls, and filter chains that amount to arbitrary code execution.

**Embedded Lua or Starlark (Rejected)**
A sandboxed scripting language for safe embedded logic. Rejected because it adds a second language to the stack and still violates the "no code in YAML" principle. If it is Turing-complete, it is code.

**Gated `exec` blocks with cryptographic signing (Rejected)**
Allowing Python scripts only if signed by an approved key. Rejected because the complexity is enormous and the failure mode (compromised signing key) is catastrophic.

## Notes

The "SQL of data playbooks" positioning depends entirely on this decision. If we add code escapes, we become yet another workflow platform. The discipline is the product.