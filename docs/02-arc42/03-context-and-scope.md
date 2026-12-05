# 3. Context and scope

The system is the Portfolio Site: the static files, the browser code that runs them, and the way the browser uses Firebase. The picture is in [C4 Level 1: System Context](../03-c4-model/01-system-context.md).

## Business context

| Actor | What it sends to the system | What it gets back |
|-------|-----------------------------|-------------------|
| Visitor | Page requests and clicks on the contact call to action. | The portfolio page. |
| Site owner | Login details, text edits, a profile photo, card edits and the card order. | The live page with the saved changes, and a toast for each save. |

## Technical context

| Interface | Protocol / format | Channel |
|-----------|-------------------|---------|
| Page files to browsers | HTTPS, HTML, CSS, JavaScript | GitHub Pages |
| Firebase Auth | Firebase SDK, email and password | HTTPS, compat SDK 11.6.0 |
| Firestore | Firebase SDK, document reads and writes | HTTPS, compat SDK 11.6.0 |
| Firebase Storage | Firebase SDK, file upload and download URL | HTTPS, compat SDK 11.6.0 |
| Public CDNs | Script and stylesheet tags | HTTPS (cdnjs, gstatic, Google Fonts) |
| IP lookup API | HTTPS, JSON (`ip` field) | ipify, called only when an allow list exists |
| Browser local storage | Key `portfolio-theme` | Web Storage |

Firebase settings come from `assets/js/firebase-config.js`, not from environment variables. No endpoint or key value is written in these docs.

The social links and the contact link in the page point to placeholder addresses. They are not external systems yet.

## Scope

- **In scope:** the static page, its styles and scripts, the browser's use of Firebase, and the deploy workflow.
- **Out of scope:** the Firebase project itself, its security rules, the domain name and the content of the external links.

**Evidence:** `index.html`, `assets/js/auth.js`, `assets/js/app.js`, `assets/js/editor.js`, `assets/js/drag-drop.js`, `assets/js/firebase-config.js`, `.github/workflows/deploy.yml`
