# Documentation

This folder documents the portfolio site in this repository. The site is a static page with browser scripts. Firebase adds login and content storage for the owner's editing mode.

Last reviewed: 2026-12-05.

## What is in this folder

| Path | What it holds |
|------|---------------|
| [architecture/](architecture/README.md) | arc42 architecture documentation, one file per section (12 sections). |
| [adr/](adr/README.md) | Architecture Decision Records: the decisions that shape the system, an index, and a blank template. |
| [requirements/traceability-matrix.md](requirements/traceability-matrix.md) | Requirements traceability matrix: each requirement linked to its design, code, tests and status. |

Two existing notes sit at the repository root, outside this folder: [ARCHITECTURE.md](../ARCHITECTURE.md) and [CLAUDE.md](../CLAUDE.md). This set does not replace them.

## Docs as code

- Docs live in this repository, next to the code they describe.
- Docs are Markdown. Diagrams are Mermaid blocks, which GitHub renders.
- A change that alters design, structure or requirements updates the docs in the same pull request as the code.
- A new architectural decision gets a new ADR. Do not rewrite an accepted ADR. To change a decision, write a new ADR that supersedes it, and update the status of the old one.
- Every new requirement gets a row in the traceability matrix.
- Statements the code does not show directly are marked (inferred).
- Docs never contain secrets, personal data or real contact details.

ADRs 0001 to 0005 were reconstructed from the code on 2026-12-05. Each one is marked Backfilled.
