# ADR-004: Extensions Discovered via Entry Points; Core Carries No Vendor SDKs

- **Status:** Accepted
- **Date:** 2026-11-10
- **Decider(s):** Jorge Alegre Vilches
- **Applies from:** v0.1.0

## Context

I needed a way for the community to add connectors (HTTP, SQL, MongoDB) without modifying the Braidpipe core. At the same time, I wanted to avoid shipping heavy vendor SDKs (boto3, elasticsearch-py, etc.) inside the base package. The extension model needed to be stable enough that we could freeze the YAML grammar in 2027 without breaking third-party code.

## Decision

Extensions are independent Python packages that declare an **entry point** under the group `braidpipe.extensions`. The core engine discovers them at import time via `importlib.metadata`. The core repository ships only a minimal SDK (`braidpipe.extensions.sdk`) and a handful of reference implementations (generator, stdin, stdout). Vendor-specific logic lives in external packages or community repositories.

This determines the **grammar freeze posture**: because the engine only knows about abstract `SourceExtension`, `DestinationExtension`, and `StatementExtension` interfaces, the YAML grammar can evolve without tracking vendor API drift.

## Consequences

**Positive**
- **Core stays small:** The base package does not bloat with SDKs for services the user may never use.
- **Community ownership:** Contributors maintain their own connectors. A breaking change in the Stripe API is the Stripe connector maintainer’s issue, not a Braidpipe core release blocker.
- **Composable installs:** Users install only what they need: `pip install braidpipe-py[http,sql]` or individual connector packages.

**Negative**
- **Version skew:** A connector written for SDK v0.2.0 may break with engine v0.5.0 if the abstract base class changes. We mitigate this with semantic versioning of the SDK and deprecation windows.
- **Discovery friction:** Users must know which extension package to install. We address this with a curated registry (`braidpipe/awesome-braidpipe`) and future CLI search (`braidpipe extensions search stripe`).

## Alternatives Considered

**Monolithic built-in extensions (Rejected)**
Shipping all connectors inside the core repository. Rejected because it couples the release cadence of Braidpipe to the release cadence of dozens of vendor SDKs. A security patch in `elasticsearch-py` would force a Braidpipe core release.

**Dynamic import from arbitrary filesystem paths (Rejected)**
Allowing `PYTHONPATH` hacks or `sys.path` manipulation to load extensions. Rejected because it is insecure, unreproducible, and breaks in packaged environments.

**Git submodule model (Rejected)**
Including community extensions as git submodules. Rejected because it reintroduces tight coupling at the repository level and complicates CI for the core.

## Notes

The entry point string is the extension’s public contract. Changing the interface after community adoption requires a formal deprecation cycle (minimum two minor versions). The core team reviews SDK changes personally.