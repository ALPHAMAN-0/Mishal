# Architecture (arc42)

This is the arc42 architecture documentation for the portfolio site. The site is one static HTML page (`index.html`), one stylesheet and five vanilla JavaScript files. The browser loads GSAP and the Firebase compat SDK from public CDNs. Firebase provides login, content storage and image storage for the owner's editing mode. A GitHub Actions workflow publishes the site to GitHub Pages.

Last reviewed: 2026-12-05.

## Sections

1. [Introduction and goals](01-introduction-and-goals.md)
2. [Architecture constraints](02-architecture-constraints.md)
3. [Context and scope](03-context-and-scope.md)
4. [Solution strategy](04-solution-strategy.md)
5. [Building block view](05-building-block-view.md)
6. [Runtime view](06-runtime-view.md)
7. [Deployment view](07-deployment-view.md)
8. [Crosscutting concepts](08-crosscutting-concepts.md)
9. [Architecture decisions](09-architecture-decisions.md)
10. [Quality requirements](10-quality-requirements.md)
11. [Risks and technical debt](11-risks-and-technical-debt.md)
12. [Glossary](12-glossary.md)

Related: [ADR index](../adr/README.md) and [requirements traceability matrix](../requirements/traceability-matrix.md).
