# 8. Crosscutting concepts

## Authentication and authorisation

- Firebase Auth with email and password. `assets/js/auth.js` listens for the auth state.
- A signed-in user turns on admin mode. Admin mode adds the `admin-mode` class to `body`, shows admin-only controls, and makes cards draggable.
- The client check controls the interface only. The code comment in `assets/js/auth.js` says that Firestore and Storage rules enforce real permissions. Those rules are not in the repository, so this cannot be verified here.
- Visibility of the admin button is also set per IP, with the allow list read from Firestore. This is a display control, not a security control.

## Validation

- The login form uses required email and password fields (`index.html`).
- The photo upload rejects files over 5 MB (`assets/js/editor.js`). This check runs only in the browser.
- Single-line edits trim whitespace. An empty edit keeps the old text.
- No server-side validation exists.

## Error handling

- Firestore and Storage calls use promise `catch` handlers. Failures log a warning or error to the console.
- Skills and projects fall back to the built-in defaults when a read fails or the collection is empty.
- Login errors show short messages. The messages for unknown user, wrong password and too many attempts are specific. Other errors show "Invalid credentials".
- Save, delete, upload and order results show a toast from `showToast` in `assets/js/app.js`.
- When Firebase is not configured, the code logs a warning and the page keeps working with the defaults.

## Logging

Console output only: `console.warn` for read and setup problems, `console.error` for failed writes and uploads. No logging service is used.

## Persistence

| Store | What is kept | Written by |
|-------|--------------|------------|
| Firestore collection `content`, document `main` | Text fields keyed by `data-field`, and the profile photo URL. | `assets/js/editor.js` |
| Firestore collection `skills` | Skill name, proficiency and order. | `assets/js/editor.js` |
| Firestore collection `projects` | Title, description, tags, demo and repo links, and order. | `assets/js/editor.js` |
| Firestore collection `settings`, document `order` | Card id lists, one list per container. | `assets/js/drag-drop.js` |
| Firestore collection `settings`, document `access` | Allowed IP list (read only in the code). | Written outside this repository (inferred). |
| Firebase Storage, fixed object name avatar under a profile folder | Profile photo. | `assets/js/editor.js` |
| Browser local storage, key `portfolio-theme` | Light or dark theme. | `assets/js/app.js` |

## Output escaping

- Card text is passed through `escapeHtml` before it is placed in HTML (`assets/js/editor.js`).
- The proficiency value is inserted into a style attribute without escaping or number checks.
- Project links are escaped as HTML but their scheme is not checked.
- See [section 11](11-risks-and-technical-debt.md) for both gaps.

## Presentation and accessibility

- Theme is set by a `data-theme` attribute on the `html` element. Colours come from `assets/css/style.css`.
- Motion is skipped when the visitor asks for reduced motion (`assets/js/app.js`).
- The theme button has an `aria-label`. The profile image has `alt` text.
- Without GSAP, the code shows all animated elements at once.

## Internationalisation

Not applicable: the page is in English only (`lang="en"` in `index.html`). No translation mechanism exists.

## Configuration

Firebase settings are a JavaScript object in `assets/js/firebase-config.js`. Changing them means editing that file.
