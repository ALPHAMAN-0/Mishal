# 3. Context and scope

## Business context

| Actor | Exchange with the system |
|-------|--------------------------|
| Visitor | Reads the portfolio page and follows the contact call to action. |
| Site owner | Signs in, edits text, the profile photo and the cards, and sets the order of the cards. |

## Technical context

```mermaid
flowchart LR
    visitor["Visitor browser"]
    owner["Owner browser in admin mode"]
    site["Portfolio static site"]
    pages["GitHub Pages"]
    firebase["Firebase Auth Firestore and Storage"]
    cdn["Public CDNs for GSAP Firebase SDK and Google Fonts"]
    ipify["Public IP lookup API"]
    visitor -->|"reads page"| site
    owner -->|"signs in and edits"| site
    pages -->|"serves files"| site
    site -->|"loads scripts and fonts"| cdn
    site -->|"reads and writes content"| firebase
    site -->|"looks up visitor IP"| ipify
```

| External system | How the site uses it | Source |
|-----------------|----------------------|--------|
| Firebase Auth | Email and password login for the owner. | `assets/js/auth.js` |
| Firestore | Reads and writes the content, skills, projects, card order and IP allow list. | `assets/js/app.js`, `assets/js/editor.js`, `assets/js/drag-drop.js` |
| Firebase Storage | Stores the uploaded profile photo. | `assets/js/editor.js` |
| GSAP and ScrollTrigger | Animations. Loaded by script tags from a public CDN. | `index.html` |
| Firebase compat SDK | Loaded by script tags from a public CDN. | `index.html` |
| Google Fonts | Typefaces. Loaded by a stylesheet link. | `index.html` |
| Public IP lookup API | Called only when an allow list exists. Decides whether the admin button is shown. | `assets/js/app.js` |
| GitHub Pages | Hosts the published site. | `.github/workflows/deploy.yml` |

The social links and the contact link in `index.html` point to placeholder addresses. They are not real external systems yet.

## Scope

- **In scope:** the static page, its styles and scripts, the browser's use of Firebase, and the deploy workflow.
- **Out of scope:** the Firebase project itself, its security rules, the domain name, and the content of the external links.
