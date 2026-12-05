# 12. Glossary

| Term | Meaning in this repository |
|------|----------------------------|
| Admin mode | The state after login. Adds the `admin-mode` class to `body` and shows the edit controls. |
| ADR | Architecture Decision Record. A short file that records one decision. See [adr/](../adr/README.md). |
| arc42 | The architecture documentation template used in this folder. |
| Card | A skill or project block in the page. Cards can be edited, deleted and reordered in admin mode. |
| Compat SDK | The Firebase JavaScript SDK in its compatibility form, loaded as global scripts. |
| Content document | The Firestore document `main` in the `content` collection. Holds the editable text. |
| Default data | The skill and project lists written in `assets/js/app.js`. Shown when Firebase is missing or empty. |
| `data-field` | HTML attribute that names an editable value. The name is the key in the content document. |
| Editable | Marker class for text that the owner can change in admin mode. |
| Firestore | Firebase document database. Used for content, skills, projects, order and the IP list. |
| Firebase Auth | Firebase login service. Used for email and password login. |
| Firebase Storage | Firebase file storage. Used for the profile photo. |
| GitHub Pages | GitHub hosting for static sites. Serves the published site. |
| GSAP | GreenSock Animation Platform. The animation library. |
| IP allow list | List of IP addresses that can see the admin button. Stored in Firestore. |
| Mermaid | Text notation for diagrams. GitHub renders Mermaid blocks in Markdown. |
| NFR | Non-functional requirement. |
| FR | Functional requirement. |
| RTM | Requirements traceability matrix. See [requirements/traceability-matrix.md](../requirements/traceability-matrix.md). |
| ScrollTrigger | GSAP plugin that starts animations on scroll. |
| Toast | Short message shown after a save, delete, upload or error. |
