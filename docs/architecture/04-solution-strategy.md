# 4. Solution strategy

Each row names a key choice, its evidence, and the ADR that records it.

| Area | Choice | Why (evidence or inferred) | ADR |
|------|--------|----------------------------|-----|
| Front end | Static HTML, CSS and vanilla JavaScript with no build step. | No package manifest exists. `index.html` loads each script directly (inferred: the goal is low setup cost). | [ADR-0002](../adr/0002-static-site-without-build-step.md) |
| Structure | One script per concern in `assets/js/`, with global functions. | File names match the concerns, and load order is fixed in `index.html`. | [ADR-0002](../adr/0002-static-site-without-build-step.md) |
| Backend | Firebase Auth, Firestore and Storage, used from the browser. | The code calls the compat SDK directly, and the repository has no server code. | [ADR-0003](../adr/0003-firebase-as-backend.md) |
| Editing | In-place editing in a client-side admin mode, turned on by login. | Editing controls exist only in admin mode, which the login state sets. | [ADR-0005](../adr/0005-in-place-editing-with-admin-mode.md) |
| Hosting | GitHub Pages, published by a GitHub Actions workflow on push to main. | `.github/workflows/deploy.yml` | [ADR-0004](../adr/0004-github-pages-deployment.md) |
| Animation | GSAP with ScrollTrigger from a CDN. | Loaded in `index.html`, guarded in `assets/js/app.js`. Minor choice. | None (minor choice) |
| Resilience | Built-in default content when Firebase is missing or empty. | `renderDefaultSkills` and `renderDefaultProjects` in `assets/js/app.js`. Part of [ADR-0003](../adr/0003-firebase-as-backend.md). | [ADR-0003](../adr/0003-firebase-as-backend.md) |

Quality goals that drive these choices are listed in [section 1](01-introduction-and-goals.md).
