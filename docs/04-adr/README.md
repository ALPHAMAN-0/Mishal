# Architecture Decision Records

This folder records the significant technical decisions of the Portfolio Site in the [MADR](https://adr.github.io/madr/) format: one file per decision, numbered, never deleted. Decisions 0002 to 0005 were backfilled from the code on 2026-12-05 and converted to MADR on 2026-12-06. Their dates are the earliest git evidence.

| ADR | Title | Status | Date |
|-----|-------|--------|------|
| [0001](0001-use-markdown-architectural-decision-records.md) | Use Markdown Architectural Decision Records | accepted | 2026-12-05 |
| [0002](0002-static-site-without-build-step.md) | Static site without a build step | accepted | 2026-04-10 |
| [0003](0003-firebase-as-backend.md) | Firebase as the backend | accepted | 2026-04-10 |
| [0004](0004-github-pages-deployment.md) | Deploy to GitHub Pages with GitHub Actions | accepted | 2026-04-10 |
| [0005](0005-in-place-editing-with-admin-mode.md) | In-place editing with a client-side admin mode | accepted | 2026-04-10 |

## Adding a decision

1. Copy [template.md](template.md) to the next free number, for example `0006-short-title.md`.
2. Fill it in with `status: proposed`, and commit it in the same commit or pull request as the code change.
3. Set `status: accepted` when the change is merged, and add a row to this table and to [arc42 §9](../02-arc42/09-architecture-decisions.md).
4. To change an accepted decision, write a new ADR and set the old one's status to `superseded by ADR-NNNN`. Do not edit the content of the old ADR.
