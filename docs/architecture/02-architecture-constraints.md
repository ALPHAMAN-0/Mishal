# 2. Architecture constraints

## Technical constraints

| Constraint | Evidence |
|------------|----------|
| Static HTML, CSS and vanilla JavaScript only. No framework. | `index.html`, `assets/js/` |
| No package manifest, no build step and no test runner. | No package.json, go.mod, pyproject.toml or Cargo.toml at the repository root. |
| The code runs entirely in the browser. There is no server code. | File list of the repository. |
| GSAP 3.12.5 and ScrollTrigger load from a public CDN. | `index.html` |
| Firebase 11.6.0 compat SDKs (App, Auth, Firestore, Storage) load from a public CDN. | `index.html` |
| Hosting is GitHub Pages, deployed from the main branch. | `.github/workflows/deploy.yml` |
| Firebase settings are hard-coded in a committed JavaScript file, not read from environment variables. | `assets/js/firebase-config.js` |
| Firestore and Storage security rules are not in the repository. | No rules files found. |

## Organisational constraints

Not applicable: the repository holds no team, review or release rules. The root notes contain "TODO: verify" placeholders for build, test and rule sections, so no rules are documented.

## Conventions

These conventions are observed in the code and in the root `ARCHITECTURE.md`.

- Lowercase, hyphenated file names under `assets/` (for example `drag-drop.js`, `firebase-config.js`).
- Inline `onclick` handlers in `index.html` call global functions defined in the scripts.
- Editable text has the class `editable` and a `data-field` name. The name is the key in the Firestore content document.
- Admin-only controls have the class `admin-only`.
- Scroll-reveal elements have the classes `reveal` and `reveal-child`.
- Script load order in `index.html`: GSAP, Firebase SDK, `firebase-config.js`, `auth.js`, `drag-drop.js`, `editor.js`, `app.js`.
- Global functions and global variables. The scripts do not use ES modules.
- The profile image falls back from `assets/images/profile.webp` to `assets/images/profile.png` through an `onerror` handler.
