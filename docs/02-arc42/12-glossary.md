# 12. Glossary

| Term | Definition |
|------|------------|
| ADR | Architecture Decision Record. A short file that records one decision. See the [ADR index](../04-adr/README.md). |
| Admin mode | The state after login. Adds the `admin-mode` class to `body` and shows the edit controls. |
| arc42 | The 12-section architecture template used in this folder. |
| Card | A skill or project block in the page. Cards can be edited, deleted and reordered in admin mode. |
| C4 model | The set of architecture diagrams at four zoom levels, plus deployment. See the [C4 model](../03-c4-model/README.md). |
| Compat SDK | The Firebase JavaScript SDK in its compatibility form, loaded as global scripts. |
| Content document | The Firestore document `main` in the `content` collection. Holds the editable text. |
| `data-field` | HTML attribute that names an editable value. The name is the key in the content document. |
| Default data | The skill and project lists written in `assets/js/app.js`. Shown when Firebase is missing or empty. |
| Editable | Marker class for text that the owner can change in admin mode. |
| FR | Functional requirement. See the [RTM](../05-rtm/README.md). |
| Firebase Auth | Firebase login service. Used for email and password login. |
| Firebase Storage | Firebase file storage. Used for the profile photo. |
| Firestore | Firebase document database. Used for content, skills, projects, order and the IP list. |
| GitHub Pages | GitHub hosting for static sites. Serves the published site. |
| GSAP | GreenSock Animation Platform. The animation library. |
| IP allow list | List of IP addresses that can see the admin button. Stored in Firestore. |
| MADR | Markdown Architectural Decision Records, the ADR format used here. |
| Mermaid | Text notation for diagrams. GitHub renders Mermaid blocks in Markdown. |
| NFR | Non-functional requirement. See the [RTM](../05-rtm/README.md#non-functional-requirements). |
| RTM | Requirements traceability matrix. See the [RTM](../05-rtm/README.md). |
| ScrollTrigger | GSAP plugin that starts animations on scroll. |
| Toast | Short message shown after a save, delete, upload or error. |

**Evidence:** `assets/js/`, `index.html`, `docs/04-adr/`
