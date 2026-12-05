# 5. Building block view

The repository is small, so this section gives level 1 as a diagram and table, and level 2 as a table of the script modules.

## Level 1

```mermaid
flowchart TD
    page["index.html page markup"]
    style["assets/css/style.css"]
    cfg["assets/js/firebase-config.js"]
    auth["assets/js/auth.js"]
    dnd["assets/js/drag-drop.js"]
    editor["assets/js/editor.js"]
    app["assets/js/app.js"]
    fb["Firebase services"]
    gsap["GSAP library"]
    page --> style
    page --> gsap
    page --> cfg
    page --> auth
    page --> dnd
    page --> editor
    page --> app
    cfg --> fb
    auth --> fb
    editor --> fb
    dnd --> fb
    app --> fb
    app --> gsap
```

| Block | Responsibility | Source path |
|-------|----------------|-------------|
| Page markup | Sections, login modal, admin button, script tags. | `index.html` |
| Stylesheet | All styling, light and dark themes, animation start states. | `assets/css/style.css` |
| Firebase configuration | Holds the Firebase settings and starts the SDK when they are real. | `assets/js/firebase-config.js` |
| Authentication | Login, logout and admin mode. | `assets/js/auth.js` |
| Editing | Inline text editing, photo upload, add and delete for cards. | `assets/js/editor.js` |
| Drag and drop | Reorders cards in admin mode and saves the order. | `assets/js/drag-drop.js` |
| Application | Startup, data loading, defaults, theme, services accordion, animations, IP check, toasts. | `assets/js/app.js` |
| Images | Profile photo in three formats, and an SVG default avatar. | `assets/images/` |
| Unused source image | Raw HEIC photo. Not referenced by any page. | `image/IMG_9513.HEIC` |
| External: GSAP | Animation library. | CDN script tags in `index.html` |
| External: Firebase | Auth, Firestore and Storage. | CDN script tags in `index.html` |

## Level 2: script modules

| Module | Main functions | Source path |
|--------|----------------|-------------|
| Firebase configuration | `firebaseConfig` object, `isFirebaseConfigured`, sets `firebaseReady`, `db`, `auth` and `storage`. | `assets/js/firebase-config.js` |
| Authentication | `initAuth`, `enterAdminMode`, `exitAdminMode`, `handleLoginSubmit`, `handleLogout`, `handleFabClick`. | `assets/js/auth.js` |
| Editing | `initEditor`, `startEditing`, `debouncedSave`, `uploadProfilePic`, `addSkillCard`, `addProjectCard`, `deleteCard`, `saveCardData`, `escapeHtml`. | `assets/js/editor.js` |
| Drag and drop | `initDragDrop`, `initContainer`, `getDragAfterElement`, `saveOrder`. | `assets/js/drag-drop.js` |
| Application | `DOMContentLoaded` setup, `initGSAPAnimations`, `initTheme`, `toggleTheme`, `toggleService`, `filterWork`, `loadPortfolioData`, `loadContentFromFirestore`, `loadSkillsFromFirestore`, `loadProjectsFromFirestore`, `applyOrder`, `renderDefaultSkills`, `renderDefaultProjects`, `checkIPAccess`, `showToast`. | `assets/js/app.js` |
