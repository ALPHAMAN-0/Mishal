# 5. Building block view

The repository is small, so the blocks below match the C4 containers and components.

## Level 1: whitebox of the whole system

The Portfolio Site is one container, the Portfolio Page, plus browser local storage and the external services. See [C4 Level 2: Container](../03-c4-model/02-container.md).

| Building block | Responsibility | Source path |
|----------------|----------------|-------------|
| Portfolio Page | The page markup, the styles and the scripts, run by the browser. | `index.html`, `assets/css/style.css`, `assets/js/` |
| Browser local storage | Holds the theme choice (`portfolio-theme`). | Web Storage in the browser |
| Images | Profile photo in three formats, and an SVG default avatar. | `assets/images/` |
| Source image | A raw HEIC photo that no page references. | `image/IMG_9513.HEIC` |
| Firebase | Auth, Firestore and Storage, called from the browser. | `assets/js/firebase-config.js` and the SDK tags in `index.html` |
| Public CDNs | GSAP, the Firebase SDK and Google Fonts. | Script and stylesheet tags in `index.html` |
| IP lookup API | Visitor IP, used only when an allow list exists. | `assets/js/app.js` (`checkIPAccess`) |

## Level 2: inside the Portfolio Page

The modules and their functions are in [C4 Level 3: Component](../03-c4-model/03-component.md). Their main functions are below.

| Module | Main functions | Source path |
|--------|----------------|-------------|
| Page Markup | Sections, login modal, admin button, `data-field` markers, script tags. | `index.html` |
| Stylesheet | Light and dark themes, layout, start state of animated elements. | `assets/css/style.css` |
| Firebase Config | `firebaseConfig` object, `isFirebaseConfigured`, sets `firebaseReady`, `db`, `auth` and `storage`. | `assets/js/firebase-config.js` |
| Auth Module | `initAuth`, `enterAdminMode`, `exitAdminMode`, `handleLoginSubmit`, `handleLogout`, `handleFabClick`. | `assets/js/auth.js` |
| Editor Module | `initEditor`, `startEditing`, `debouncedSave`, `uploadProfilePic`, `addSkillCard`, `addProjectCard`, `deleteCard`, `saveCardData`, `escapeHtml`. | `assets/js/editor.js` |
| Drag and Drop Module | `initDragDrop`, `initContainer`, `getDragAfterElement`, `saveOrder`. | `assets/js/drag-drop.js` |
| App Module | `DOMContentLoaded` set-up, `initGSAPAnimations`, `initTheme`, `toggleTheme`, `toggleService`, `filterWork`, `loadPortfolioData`, `loadContentFromFirestore`, `loadSkillsFromFirestore`, `loadProjectsFromFirestore`, `applyOrder`, `renderDefaultSkills`, `renderDefaultProjects`, `checkIPAccess`, `showToast`. | `assets/js/app.js` |

## Important interfaces between modules

- Global `db`, `auth`, `storage` and `firebaseReady` are set by Firebase Config and read by the other modules.
- Global `isAdminMode` is set by Auth Module and read by Editor Module and Drag and Drop Module.
- The body class `admin-mode` and the `draggable` attribute on cards are set by Auth Module and read by CSS and Drag and Drop Module.
- Card elements carry `data-id`. Drag and Drop Module saves the list of these ids to `settings/order`, and App Module reads it back in `applyOrder`.

**Evidence:** `index.html`, `assets/css/style.css`, `assets/js/firebase-config.js`, `assets/js/auth.js`, `assets/js/editor.js`, `assets/js/drag-drop.js`, `assets/js/app.js`, `assets/images/`, `image/IMG_9513.HEIC`
