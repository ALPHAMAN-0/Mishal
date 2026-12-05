# C4 Level 2: Container, Portfolio Site

This diagram opens the Portfolio Site box. The site has one runnable container, the Portfolio Page, which the browser runs. It also uses the browser's local storage and the external services. It is for technical readers.

```mermaid
flowchart TB
    visitor(["<b>Visitor</b><br/>[Person]"])
    owner(["<b>Site owner</b><br/>[Person]"])
    subgraph site ["Portfolio Site [Software System]"]
        page["<b>Portfolio Page</b><br/>[Container: HTML, CSS, vanilla JavaScript]<br/>Shows the portfolio and the admin editing mode"]
        local[("<b>Browser local storage</b><br/>[Container: Web Storage]<br/>Keeps the theme choice")]
    end
    fb["<b>Firebase</b><br/>[External System]<br/>Auth, Firestore and Storage"]
    cdn["<b>Public CDNs</b><br/>[External System]<br/>GSAP, Firebase SDK and Google Fonts"]
    ipapi["<b>IP lookup API</b><br/>[External System]<br/>ipify"]
    pages["<b>GitHub Pages</b><br/>[External System]"]

    visitor -->|"Reads the page using<br/>[HTTPS]"| page
    owner -->|"Signs in and edits using<br/>[HTTPS]"| page
    pages -->|"Serves the files using<br/>[HTTPS]"| page
    page -->|"Signs in, reads and writes content using<br/>[Firebase SDK over HTTPS]"| fb
    page -->|"Loads scripts and fonts using<br/>[HTTPS]"| cdn
    page -->|"Reads the visitor IP address using<br/>[HTTPS/JSON]"| ipapi
    page -->|"Reads and writes the theme using<br/>[localStorage API]"| local

    classDef c4person fill:#08427b,stroke:#052e56,color:#ffffff
    classDef c4container fill:#438dd5,stroke:#2e6295,color:#ffffff
    classDef c4external fill:#999999,stroke:#6b6b6b,color:#ffffff
    class visitor,owner c4person
    class page,local c4container
    class fb,cdn,ipapi,pages c4external
    style site fill:none,stroke:#444444,stroke-dasharray:5 5
```

## Elements

| Element | Type | Technology | Responsibility |
|---------|------|------------|----------------|
| Portfolio Page | Container | HTML, CSS, vanilla JavaScript, no build step | Runs in the browser. Renders the sections, the cards, the admin mode and the animations. |
| Browser local storage | Container (data store) | Web Storage | Holds the key `portfolio-theme` with the light or dark choice. |
| Firebase | External System | Firebase compat SDK 11.6.0 | Owner login (Auth), content, cards, order and allow list (Firestore), profile photo (Storage). |
| Public CDNs | External System | cdnjs, gstatic, Google Fonts | Serve the GSAP 3.12.5 library, the Firebase SDK and the typefaces. |
| IP lookup API | External System | ipify | Returns the visitor's public IP. Called only when an allow list exists. |
| GitHub Pages | External System | GitHub Pages | Serves the published files. See [Deployment](05-deployment.md). |

## Relationships

| From | To | Description | Protocol / technology |
|------|----|-------------|-----------------------|
| Visitor | Portfolio Page | Reads the page | HTTPS |
| Site owner | Portfolio Page | Signs in, edits text, photo and cards | HTTPS |
| GitHub Pages | Portfolio Page | Serves the files | HTTPS |
| Portfolio Page | Firebase | Signs in, reads and writes content, uploads the photo | Firebase SDK over HTTPS |
| Portfolio Page | Public CDNs | Loads scripts and fonts | HTTPS |
| Portfolio Page | IP lookup API | Reads the visitor IP address | HTTPS, JSON |
| Portfolio Page | Browser local storage | Reads and writes the theme | localStorage API |

The Level 3 page shows the modules inside the Portfolio Page.

**Evidence:** `index.html` (script and stylesheet tags, login form, admin button), `assets/js/app.js` (`checkIPAccess`, `initTheme`, `toggleTheme`), `assets/js/firebase-config.js`, `assets/js/editor.js` (`uploadProfilePic`)
