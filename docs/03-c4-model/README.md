# C4 model

The C4 model shows the architecture as a set of maps at increasing zoom: the system in its setting, then its containers, then the components inside one container. The diagrams here are the single source for the architecture pictures in this set. arc42 links to these pages instead of copying them.

| Level | Page | Shows | Audience |
|-------|------|-------|----------|
| 1 | [System context](01-system-context.md) | The site as one box, its visitors and the external systems it uses | Everyone |
| 2 | [Container](02-container.md) | The browser page, the browser's local storage and the external services | Technical readers |
| 3 | [Component](03-component.md) | The script and markup modules inside the Portfolio Page | Developers |
| 4 | [Code](04-code.md) | Not applicable here (see the page) | Developers |
| Supplementary | [Deployment](05-deployment.md) | Where the files are built, hosted and served | Developers, owner |

## Legend

```mermaid
flowchart LR
    p(["<b>Person</b><br/>[Person]"])
    s["<b>Software system</b><br/>[Software System]<br/>the system described"]
    c["<b>Container</b><br/>[Container: technology]"]
    k["<b>Component</b><br/>[Component: technology]"]
    x["<b>External system</b><br/>[External System]"]
    d[("<b>Data store</b><br/>[Container: technology]")]
    classDef c4person fill:#08427b,stroke:#052e56,color:#ffffff
    classDef c4system fill:#1168bd,stroke:#0b4884,color:#ffffff
    classDef c4container fill:#438dd5,stroke:#2e6295,color:#ffffff
    classDef c4component fill:#85bbf0,stroke:#5d82a8,color:#000000
    classDef c4external fill:#999999,stroke:#6b6b6b,color:#ffffff
    class p c4person
    class s c4system
    class c,d c4container
    class k c4component
    class x c4external
```

Arrows are one-way and labelled with what they do and the protocol or technology they use.

## Names used on every page

These names are used the same way in every C4 page, in arc42, in the ADRs and in the RTM.

| Name | C4 type | Meaning in this repository |
|------|---------|----------------------------|
| Visitor | Person | Anyone who reads the public page. |
| Site owner | Person | The owner, who signs in with the admin login and edits the page. |
| Portfolio Site | Software System | The static site in this repository. |
| Portfolio Page | Container | The HTML, CSS and JavaScript files that the browser runs. |
| Browser local storage | Container (data store) | Keeps the light or dark theme choice (`portfolio-theme`). |
| Page Markup | Component | `index.html`: sections, login modal, admin button and script tags. |
| Stylesheet | Component | `assets/css/style.css`: styling, themes and start states of animations. |
| Firebase Config | Component | `assets/js/firebase-config.js`: Firebase settings and SDK start-up. |
| Auth Module | Component | `assets/js/auth.js`: login, logout and admin mode. |
| Editor Module | Component | `assets/js/editor.js`: inline text editing, photo upload, add and delete card. |
| Drag and Drop Module | Component | `assets/js/drag-drop.js`: card reordering in admin mode. |
| App Module | Component | `assets/js/app.js`: start-up, data loading, defaults, theme, accordion, filter and toasts. |
| Firebase | External System | Firebase Auth (login), Firestore (content, cards, order, access list) and Storage (profile photo). |
| Public CDNs | External System | cdnjs (GSAP and ScrollTrigger), gstatic (Firebase compat SDK) and Google Fonts. |
| IP lookup API | External System | The ipify API, called only when an IP allow list exists. |
| GitHub Pages | External System | Hosts the published files. |
| GitHub Actions | External System | Runs the deploy workflow on push to main. |

## Notation rules used here

1. Every element has a name, a type in brackets, a technology where one applies and a one-line responsibility.
2. Every arrow has a verb phrase and a protocol or technology in brackets.
3. Every diagram page has a heading that names its level and scope.
4. Each diagram has about 15 elements or fewer.
5. Names are the ones in the table above.
6. Only what the code or configuration shows is drawn. Platform behaviour that the code does not call directly is not drawn.

**Evidence:** `index.html`, `assets/js/`, `assets/css/style.css`, `.github/workflows/deploy.yml`
