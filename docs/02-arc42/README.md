# arc42 architecture

The Portfolio Site is a single static page. Its files are one HTML page, one stylesheet and five browser scripts, with no build step and no server code. Firebase (login, content and image storage) is called from the browser for the owner's editing mode. GitHub Pages publishes the repository root through a GitHub Actions workflow.

This is the whole architecture in the 12 arc42 sections. Diagrams live in [C4 model](../03-c4-model/README.md) and decisions in the [ADR index](../04-adr/README.md). Requirements are in the [traceability matrix](../05-rtm/README.md).

| § | Section | Summary for this project |
|---|---------|--------------------------|
| 1 | [Introduction and goals](01-introduction-and-goals.md) | The portfolio page, the owner's in-browser editing and five quality goals. |
| 2 | [Architecture constraints](02-architecture-constraints.md) | Static files only, no build or test runner, Firebase settings in a committed file. |
| 3 | [Context and scope](03-context-and-scope.md) | Visitors, the owner, Firebase, the CDNs, the IP lookup API and GitHub Pages. |
| 4 | [Solution strategy](04-solution-strategy.md) | Vanilla JavaScript with global functions, Firebase from the browser, GitHub Pages hosting. |
| 5 | [Building block view](05-building-block-view.md) | One markup file, one stylesheet and five script modules. |
| 6 | [Runtime view](06-runtime-view.md) | Page load, owner sign-in and text edit, and card reordering. |
| 7 | [Deployment view](07-deployment-view.md) | Push to main, GitHub Actions uploads the root, GitHub Pages serves it. |
| 8 | [Crosscutting concepts](08-crosscutting-concepts.md) | Login and admin mode, client-side validation, persistence in Firestore and Storage, escaping. |
| 9 | [Architecture decisions](09-architecture-decisions.md) | Links to the five ADRs. |
| 10 | [Quality requirements](10-quality-requirements.md) | Quality tree and five quality scenarios. |
| 11 | [Risks and technical debt](11-risks-and-technical-debt.md) | The Firebase rules outside the repo, the published root, and unescaped values. |
| 12 | [Glossary](12-glossary.md) | Terms used in the code and the docs. |

## Quick tour

Read §1 for the purpose, §3 and §4 for the context and the main choices, and §5 for the parts. The [C4 Level 2](../03-c4-model/02-container.md) page shows the same parts as one picture.

**Evidence:** `index.html`, `assets/js/`, `assets/css/style.css`, `.github/workflows/deploy.yml`
