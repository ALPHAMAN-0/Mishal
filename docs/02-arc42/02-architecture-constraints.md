# 2. Architecture constraints

The constraints below come from the files in the repository. The project has no package manifest, so no language or framework versions are declared beyond the CDN versions in `index.html`.

## Technical constraints

| Constraint | Background / evidence |
|------------|------------------------|
| Static HTML, CSS and vanilla JavaScript only. No framework. | `index.html`, `assets/js/` |
| No package manifest, no build step and no test runner. | The repository root has no `package.json`, `go.mod`, `pyproject.toml` or `Cargo.toml`. |
| The code runs entirely in the browser. There is no server code. | The file list of the repository. |
| GSAP 3.12.5 and ScrollTrigger load from cdnjs. | `index.html` script tags. |
| Firebase 11.6.0 compat SDKs (App, Auth, Firestore, Storage) load from gstatic. | `index.html` script tags. |
| Google Fonts load by stylesheet link (Inter, Playfair Display, Dancing Script). | `index.html`. |
| Hosting is GitHub Pages, deployed from the main branch. | `.github/workflows/deploy.yml` |
| Firebase settings are hard-coded in a committed JavaScript file, not read from environment variables. | `assets/js/firebase-config.js` |
| Firestore and Storage security rules are not in the repository. | No rules files in the repository. |

## Organisational constraints

Not applicable: the repository holds no team, review or release rules. The root notes in `CLAUDE.md` mark the build, test and rule sections as open items to verify, so no rules are documented.

## Conventions

These conventions are seen in the code and in the root `ARCHITECTURE.md`.

- Lowercase, hyphenated file names under `assets/` (for example `drag-drop.js`, `firebase-config.js`).
- Inline `onclick` handlers in `index.html` call global functions defined in the scripts.
- Editable text has the class `editable` and a `data-field` name. The name is the key in the Firestore content document.
- Admin-only controls have the class `admin-only`.
- Scroll-reveal elements have the classes `reveal` and `reveal-child`.
- Script load order in `index.html`: GSAP, ScrollTrigger, the Firebase SDK, `firebase-config.js`, `auth.js`, `drag-drop.js`, `editor.js`, `app.js`.
- Global functions and global variables. The scripts do not use ES modules.
- The profile image falls back from `assets/images/profile.webp` to `assets/images/profile.png` through an `onerror` handler.

**Evidence:** `index.html`, `assets/js/firebase-config.js`, `assets/js/app.js`, `assets/js/auth.js`, `CLAUDE.md`, `ARCHITECTURE.md`
