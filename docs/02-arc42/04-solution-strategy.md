# 4. Solution strategy

The strategy is a static page with one script per concern, running against Firebase from the browser and published by GitHub Pages. Each row names a key choice, its evidence and the ADR that records it.

| Goal or problem | Approach | Evidence | Decision |
|-----------------|----------|----------|----------|
| Low setup cost, no build | Static HTML, CSS and vanilla JavaScript, with no build step. | No package manifest. `index.html` loads each script directly. | [ADR-0002](../04-adr/0002-static-site-without-build-step.md) |
| Clear code layout | One script per concern in `assets/js/`, with global functions. | File names match the concerns, and the load order is fixed in `index.html`. | [ADR-0002](../04-adr/0002-static-site-without-build-step.md) |
| Login, content and images without a server | Firebase Auth, Firestore and Storage, used from the browser. | The code calls the compat SDK directly, and the repository has no server code. | [ADR-0003](../04-adr/0003-firebase-as-backend.md) |
| Owner edits the live page | In-place editing in a client-side admin mode, turned on by login. | Edit controls exist only in admin mode, which the login state sets. | [ADR-0005](../04-adr/0005-in-place-editing-with-admin-mode.md) |
| Publish on push | GitHub Pages, published by a GitHub Actions workflow on push to main. | `.github/workflows/deploy.yml` | [ADR-0004](../04-adr/0004-github-pages-deployment.md) |
| Page still works without a backend | Built-in default cards when Firebase is missing, empty or failing. | `renderDefaultSkills` and `renderDefaultProjects` in `assets/js/app.js`. | [ADR-0003](../04-adr/0003-firebase-as-backend.md) |
| Smooth motion | GSAP with ScrollTrigger from a CDN, skipped for reduced motion. | Loaded in `index.html`, guarded in `assets/js/app.js`. | No ADR (minor choice) |

The quality goals that drive these choices are in [section 1](01-introduction-and-goals.md).

**Evidence:** `index.html`, `assets/js/app.js`, `assets/js/firebase-config.js`, `.github/workflows/deploy.yml`
