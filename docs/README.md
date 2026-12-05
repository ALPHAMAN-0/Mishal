# Portfolio Site: documentation

The Portfolio Site is a one-page portfolio in static HTML, CSS and vanilla JavaScript. The owner signs in with Firebase to edit the text, photo and cards in the browser. GitHub Pages publishes the repository root.

## The five pillars

| # | Pillar | What it answers | Start here |
|---|--------|-----------------|------------|
| 1 | Docs as Code | How these docs are written, reviewed and kept current | [01-docs-as-code](01-docs-as-code/README.md) |
| 2 | arc42 | The whole architecture, in 12 standard sections | [02-arc42](02-arc42/README.md) |
| 3 | C4 model | Architecture diagrams: context, containers, components, deployment | [03-c4-model](03-c4-model/README.md) |
| 4 | ADR (MADR) | Why each significant technical decision was made | [04-adr](04-adr/README.md) |
| 5 | RTM | Requirement, design, code and test, and the gaps | [05-rtm](05-rtm/README.md) |

## Where to start

| You are... | Read |
|------------|------|
| New to the project | [arc42 §1 Introduction](02-arc42/01-introduction-and-goals.md), then [C4 Level 1](03-c4-model/01-system-context.md) and [Level 2](03-c4-model/02-container.md) |
| About to change the code | [Docs as Code guide](01-docs-as-code/README.md) and [ADR index](04-adr/README.md) |
| Reviewing or testing | [Traceability matrix](05-rtm/README.md) |
| Running or deploying it | [arc42 §7 Deployment view](02-arc42/07-deployment-view.md) and [C4 deployment](03-c4-model/05-deployment.md) |

## Other documentation

These files are outside `docs/` and were not changed by this set. They are project notes at the repository root:

- [README.md](../README.md): the repository title and an architecture diagram.
- [ARCHITECTURE.md](../ARCHITECTURE.md): the project's own architecture note.
- [CLAUDE.md](../CLAUDE.md): working notes for AI coding assistants, with open items to verify for the build, test and rule sections.
- [Instruction.md](../Instruction.md): a note about setting up the project docs.
- Short notes on the code and components: `Firebase.md`, `GSAP.md`, `images.md`, `index.html.md`, `style.css.md`, and one `*.js.md` note for each of `app.js`, `auth.js`, `drag-drop.js`, `editor.js` and `firebase-config.js`.

## Status

| Generated | Commit | Scope |
|-----------|--------|-------|
| 2026-12-06 | `f56a519` | Whole repository. Migrated the earlier docs to the five-pillar layout, re-checked the facts against the code at this commit. |
