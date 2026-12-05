# C4 Level 1: System Context, Portfolio Site

This diagram shows the Portfolio Site as one box, the two people who use it and the external systems it depends on. It is for everyone who reads the docs.

```mermaid
flowchart TB
    visitor(["<b>Visitor</b><br/>[Person]<br/>Reads the portfolio page"])
    owner(["<b>Site owner</b><br/>[Person]<br/>Signs in and edits content in the browser"])
    site["<b>Portfolio Site</b><br/>[Software System]<br/>One-page portfolio with in-browser editing"]
    pages["<b>GitHub Pages</b><br/>[External System]<br/>Hosts and serves the published files"]
    fb["<b>Firebase</b><br/>[External System]<br/>Login, content and image storage"]
    cdn["<b>Public CDNs</b><br/>[External System]<br/>Serve GSAP, the Firebase SDK and Google Fonts"]
    ipapi["<b>IP lookup API</b><br/>[External System]<br/>Returns the visitor's public IP address"]

    visitor -->|"Reads the page using<br/>[HTTPS]"| site
    owner -->|"Signs in and edits content using<br/>[HTTPS]"| site
    pages -->|"Serves the files to browsers using<br/>[HTTPS]"| site
    site -->|"Signs in, reads and writes content using<br/>[Firebase SDK over HTTPS]"| fb
    site -->|"Loads scripts and fonts using<br/>[HTTPS]"| cdn
    site -->|"Reads the visitor IP address using<br/>[HTTPS/JSON]"| ipapi

    classDef c4person fill:#08427b,stroke:#052e56,color:#ffffff
    classDef c4system fill:#1168bd,stroke:#0b4884,color:#ffffff
    classDef c4external fill:#999999,stroke:#6b6b6b,color:#ffffff
    class visitor,owner c4person
    class site c4system
    class pages,fb,cdn,ipapi c4external
```

## Elements

| Element | Type | Technology | Responsibility |
|---------|------|------------|----------------|
| Visitor | Person | Web browser | Reads the public portfolio page. |
| Site owner | Person | Web browser | Signs in and edits text, the photo and the cards. |
| Portfolio Site | Software System | HTML, CSS, vanilla JavaScript | Shows the portfolio and the in-browser admin mode. |
| GitHub Pages | External System | GitHub Pages | Hosts the files that the deploy workflow publishes. |
| Firebase | External System | Firebase Auth, Firestore, Storage | Owner login, content, card order, allow list and profile photo. |
| Public CDNs | External System | cdnjs, gstatic, Google Fonts | Provide the GSAP library, the Firebase compat SDK and the typefaces. |
| IP lookup API | External System | ipify (HTTPS, JSON) | Gives the visitor's IP address, only when an allow list exists. |

## Relationships

| From | To | Description | Protocol / technology |
|------|----|-------------|-----------------------|
| Visitor | Portfolio Site | Reads the page | HTTPS |
| Site owner | Portfolio Site | Signs in and edits content | HTTPS |
| GitHub Pages | Portfolio Site | Serves the files | HTTPS |
| Portfolio Site | Firebase | Signs in, reads and writes content | Firebase SDK over HTTPS |
| Portfolio Site | Public CDNs | Loads scripts and fonts | HTTPS |
| Portfolio Site | IP lookup API | Reads the visitor IP address | HTTPS, JSON |

The social links and the contact link in the page point to placeholder addresses. They are not external systems yet, so they are not drawn.

**Evidence:** `index.html`, `assets/js/auth.js`, `assets/js/app.js`, `assets/js/editor.js`, `assets/js/firebase-config.js`, `.github/workflows/deploy.yml`
