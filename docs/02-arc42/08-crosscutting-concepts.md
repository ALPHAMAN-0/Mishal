# 8. Crosscutting concepts

These concepts apply across the modules. Each one lists the files that show it.

## Authentication and authorisation

- Firebase Auth with email and password. The Auth Module listens for the auth state.
- A signed-in user turns on admin mode. Admin mode adds the `admin-mode` class to `body`, shows the admin-only controls, and makes cards draggable.
- The client check controls the interface only. The comment in `assets/js/auth.js` says that Firestore and Storage rules enforce real permissions. Those rules are not in the repository, so this cannot be verified here.
- The visibility of the admin button is also set per IP, with the allow list read from Firestore. This is a display control, not a security control.

**Evidence:** `assets/js/auth.js`, `assets/js/app.js` (`checkIPAccess`), `index.html`

## Validation

- The login form uses required email and password fields (`index.html`).
- The photo upload rejects files over 5 MB (`assets/js/editor.js`). This check runs only in the browser.
- Single-line edits are trimmed. An empty edit keeps the old text.
- No server-side validation exists, because there is no server.

**Evidence:** `index.html`, `assets/js/editor.js`

## Error handling

- Firestore and Storage calls use promise `catch` handlers. Failures log a warning or an error to the console.
- Skills and projects fall back to the built-in defaults when a read fails or the collection is empty.
- Login errors show short messages. The messages for unknown user, wrong password and too many attempts are specific. Other errors show "Invalid credentials".
- Save, delete, upload and order results show a toast from `showToast` in `assets/js/app.js`.
- When Firebase is not configured, the code logs a warning and the page keeps working with the defaults.

**Evidence:** `assets/js/app.js`, `assets/js/auth.js`, `assets/js/editor.js`, `assets/js/drag-drop.js`, `assets/js/firebase-config.js`

## Logging

Console output only: `console.warn` for read and setup problems, and `console.error` for failed writes and uploads. No logging service is used.

**Evidence:** `assets/js/` (search for `console.`)

## Persistence

| Store | What is kept | Written by |
|-------|--------------|------------|
| Firestore collection `content`, document `main` | Text fields keyed by `data-field`, and the profile photo URL in `profilePic`. | Editor Module |
| Firestore collection `skills` | Skill `name`, `proficiency` and `order`. | Editor Module |
| Firestore collection `projects` | `title`, `description`, `tags`, `demoUrl`, `repoUrl` and `order`. | Editor Module |
| Firestore collection `settings`, document `order` | Card id lists, one list per container (`skills-container`, `projects-container`). | Drag and Drop Module |
| Firestore collection `settings`, document `access` | Allowed IP list in `allowedIPs` (read only in the code). | Written outside this repository (inferred). |
| Firebase Storage, object `profile/avatar` | Profile photo. | Editor Module |
| Browser local storage, key `portfolio-theme` | Light or dark theme. | App Module |

**Evidence:** `assets/js/editor.js`, `assets/js/drag-drop.js`, `assets/js/app.js`

## Output escaping

- Card text is passed through `escapeHtml` before it is placed in HTML (`assets/js/editor.js`).
- The proficiency value is inserted into a `style` attribute without escaping or a number check.
- Project links are escaped as HTML, but their scheme is not checked, so a `javascript:` link is not blocked.
- See [section 11](11-risks-and-technical-debt.md) for both gaps (R-03, R-04).

**Evidence:** `assets/js/editor.js` (`createSkillElement`, `createProjectElement`, `escapeHtml`)

## Presentation and accessibility

- The theme is set by a `data-theme` attribute on the `html` element. Colours come from `assets/css/style.css`.
- Motion is skipped when the visitor asks for reduced motion (`assets/js/app.js`).
- The theme button has an `aria-label`. The profile image has `alt` text.
- Without GSAP, the code shows all animated elements at once.

**Evidence:** `index.html`, `assets/css/style.css`, `assets/js/app.js`

## Internationalisation

Not applicable: the page is in English only (`lang="en"` in `index.html`). No translation mechanism exists.

## Configuration

Firebase settings are a JavaScript object in `assets/js/firebase-config.js`. Changing them means editing that file. No environment variables are read.

**Evidence:** `assets/js/firebase-config.js`
