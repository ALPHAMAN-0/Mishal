# C4 Level 3: Component, Portfolio Page

This diagram opens the Portfolio Page container. Its parts are one markup file, one stylesheet and five script modules that share global functions. The Portfolio Page is the only container with real structure, so it is the only one with a Level 3 diagram. It is for developers.

```mermaid
flowchart TB
    visitor(["<b>Visitor</b><br/>[Person]"])
    owner(["<b>Site owner</b><br/>[Person]"])
    subgraph page ["Portfolio Page [Container: HTML, CSS, JavaScript]"]
        markup["<b>Page Markup</b><br/>[Component: HTML]<br/>Sections, login modal, admin button, script tags"]
        style["<b>Stylesheet</b><br/>[Component: CSS]<br/>Themes, layout and animation start states"]
        cfg["<b>Firebase Config</b><br/>[Component: JavaScript]<br/>Firebase settings and SDK start-up"]
        auth["<b>Auth Module</b><br/>[Component: JavaScript]<br/>Login, logout and admin mode"]
        editor["<b>Editor Module</b><br/>[Component: JavaScript]<br/>Inline text, photo upload, add and delete cards"]
        dnd["<b>Drag and Drop Module</b><br/>[Component: JavaScript]<br/>Card reordering in admin mode"]
        app["<b>App Module</b><br/>[Component: JavaScript]<br/>Start-up, data loading, defaults, theme, filter, toasts"]
    end
    local[("<b>Browser local storage</b><br/>[Container: Web Storage]")]
    fb["<b>Firebase</b><br/>[External System]<br/>Auth, Firestore, Storage"]
    cdn["<b>Public CDNs</b><br/>[External System]"]
    ipapi["<b>IP lookup API</b><br/>[External System]"]

    visitor -->|"Views the page using<br/>[HTTPS]"| markup
    owner -->|"Edits the page using<br/>[HTTPS]"| markup
    markup -->|"Applies styles from"| style
    markup -->|"Loads GSAP and the Firebase SDK using<br/>[script tags over HTTPS]"| cdn
    cfg -->|"Initialises the SDK using<br/>[Firebase compat SDK]"| fb
    auth -->|"Signs in and out using<br/>[Firebase Auth]"| fb
    auth -->|"Turns admin mode on and off for"| editor
    auth -->|"Turns admin mode on and off for"| dnd
    editor -->|"Writes text, card and photo data using<br/>[Firestore and Storage]"| fb
    dnd -->|"Saves the card order using<br/>[Firestore]"| fb
    app -->|"Reads content, cards, order and allow list using<br/>[Firestore]"| fb
    app -->|"Reads the visitor IP address using<br/>[HTTPS/JSON]"| ipapi
    app -->|"Reads and writes the theme using<br/>[localStorage API]"| local

    classDef c4person fill:#08427b,stroke:#052e56,color:#ffffff
    classDef c4container fill:#438dd5,stroke:#2e6295,color:#ffffff
    classDef c4component fill:#85bbf0,stroke:#5d82a8,color:#000000
    classDef c4external fill:#999999,stroke:#6b6b6b,color:#ffffff
    class visitor,owner c4person
    class local c4container
    class markup,style,cfg,auth,editor,dnd,app c4component
    class fb,cdn,ipapi c4external
    style page fill:none,stroke:#444444,stroke-dasharray:5 5
```

## Elements

| Element | Type | Technology | Responsibility | Source path |
|---------|------|------------|----------------|-------------|
| Page Markup | Component | HTML | Sections, login modal, admin button, the `data-field` markers and the script tags in load order. | `index.html` |
| Stylesheet | Component | CSS | All styling, light and dark themes, and the hidden start state of animated elements. | `assets/css/style.css` |
| Firebase Config | Component | JavaScript | Holds the config object. Starts the SDK and sets `firebaseReady`, `db`, `auth` and `storage` only when the values are not placeholders. | `assets/js/firebase-config.js` |
| Auth Module | Component | JavaScript | Listens to the auth state, sets admin mode, handles login errors and logout. | `assets/js/auth.js` |
| Editor Module | Component | JavaScript | Double-click editing, debounced saves, photo upload (5 MB limit), add and delete cards. | `assets/js/editor.js` |
| Drag and Drop Module | Component | JavaScript, HTML5 drag and drop | Moves cards in the DOM and saves the card id list to `settings/order`. | `assets/js/drag-drop.js` |
| App Module | Component | JavaScript | Start-up on `DOMContentLoaded`, loading with defaults, theme, service accordion, work filter, GSAP animations, IP check and toasts. | `assets/js/app.js` |

## Relationships

| From | To | Description | Protocol / technology |
|------|----|-------------|-----------------------|
| Page Markup | Stylesheet | Applies styles | Stylesheet link |
| Page Markup | Public CDNs | Loads GSAP and the Firebase SDK | HTTPS script tags |
| Firebase Config | Firebase | Starts the SDK | Firebase compat SDK |
| Auth Module | Firebase | Signs in and out, reports auth state | Firebase Auth |
| Auth Module | Editor Module | Turns admin mode on and off | Body class `admin-mode` |
| Auth Module | Drag and Drop Module | Turns admin mode on and off | Body class `admin-mode` and `draggable` attributes |
| Editor Module | Firebase | Writes text, card and photo data | Firestore and Storage |
| Drag and Drop Module | Firebase | Saves the card order | Firestore |
| App Module | Firebase | Reads content, cards, order and allow list | Firestore |
| App Module | IP lookup API | Reads the visitor IP address (only with an allow list) | HTTPS, JSON |
| App Module | Browser local storage | Reads and writes the theme | localStorage API |

The modules share global names and load in the order set in `index.html`: Firebase Config, Auth Module, Drag and Drop Module, Editor Module, App Module. The Auth, Editor, Drag and Drop and App modules each use the `db`, `auth` and `storage` globals from Firebase Config.

**Evidence:** `index.html`, `assets/js/firebase-config.js`, `assets/js/auth.js`, `assets/js/drag-drop.js`, `assets/js/editor.js`, `assets/js/app.js`, `assets/css/style.css`
