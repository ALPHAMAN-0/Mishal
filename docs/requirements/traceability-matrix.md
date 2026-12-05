# Requirements traceability matrix

Last reviewed: 2026-12-05.

## Sources

No requirements document exists in the repository. The README has a title and an architecture diagram only. The requirements below are inferred from the code and the markup in `index.html`. Every row has source `Inferred from code`.

## Status legend

| Status | Meaning |
|--------|---------|
| Implemented | The code does what the requirement says, as far as static reading shows. |
| Partial | Some of the requirement is in the code. The gap is listed under Gaps. |
| Not implemented | Described but missing in the code. |
| Unverified | Cannot be tested from static reading, for example because the rules are outside the repository. |

## Functional requirements

| ID | Requirement | Source | Design (arc42 / ADR) | Implementation | Verification | Status |
|----|-------------|--------|----------------------|----------------|--------------|--------|
| FR-01 | Show the portfolio sections: hero, selected work, services, skills, experience and contact. | Inferred from code | [§5](../architecture/05-building-block-view.md) | `index.html`, `assets/css/style.css` | None (no automated test) | Implemented |
| FR-02 | Filter the work cards by category: All, Real Project and Exploration. | Inferred from code | [§5](../architecture/05-building-block-view.md) | `index.html`, `assets/js/app.js` | None (no automated test) | Partial |
| FR-03 | Load projects and skills from Firestore, and show built-in defaults when Firebase is not set up or a collection is empty. | Inferred from code | [§6](../architecture/06-runtime-view.md), [ADR-0003](../adr/0003-firebase-as-backend.md) | `assets/js/app.js`, `assets/js/firebase-config.js` | None (no automated test) | Implemented |
| FR-04 | Show the services as an accordion where one item is open at a time. | Inferred from code | [§5](../architecture/05-building-block-view.md) | `index.html`, `assets/js/app.js` | None (no automated test) | Implemented |
| FR-05 | Let the owner log in and log out with email and password. | Inferred from code | [§6](../architecture/06-runtime-view.md), [ADR-0003](../adr/0003-firebase-as-backend.md) | `assets/js/auth.js`, `assets/js/firebase-config.js` | None (no automated test) | Implemented |
| FR-06 | Edit marked text fields in place in admin mode and save them to Firestore. | Inferred from code | [§6](../architecture/06-runtime-view.md), [ADR-0005](../adr/0005-in-place-editing-with-admin-mode.md) | `assets/js/editor.js` | None (no automated test) | Implemented |
| FR-07 | Upload a profile photo of up to 5 MB to Firebase Storage and store its URL. | Inferred from code | [§8](../architecture/08-crosscutting-concepts.md), [ADR-0003](../adr/0003-firebase-as-backend.md) | `assets/js/editor.js` | None (no automated test) | Implemented |
| FR-08 | Add, edit and delete skill and project cards in admin mode. Delete asks for confirmation. | Inferred from code | [§6](../architecture/06-runtime-view.md), [ADR-0005](../adr/0005-in-place-editing-with-admin-mode.md) | `assets/js/editor.js` | None (no automated test) | Implemented |
| FR-09 | Reorder skill and project cards by drag and drop, and save the order. | Inferred from code | [§6](../architecture/06-runtime-view.md) | `assets/js/drag-drop.js`, `assets/js/app.js` | None (no automated test) | Implemented |
| FR-10 | Switch between light and dark theme, and remember the choice in the browser. | Inferred from code | [§5](../architecture/05-building-block-view.md) | `assets/js/app.js`, `assets/css/style.css` | None (no automated test) | Implemented |
| FR-11 | Hide the admin button for visitors whose IP address is not on the allow list. | Inferred from code | [§8](../architecture/08-crosscutting-concepts.md), [ADR-0005](../adr/0005-in-place-editing-with-admin-mode.md) | `assets/js/app.js` | None (no automated test) | Partial |

## Non-functional requirements

| ID | Requirement | Source | Design (arc42 / ADR) | Implementation | Verification | Status |
|----|-------------|--------|----------------------|----------------|--------------|--------|
| NFR-01 | Run as static files with no build step, and publish on push to main. | Inferred from code | [§7](../architecture/07-deployment-view.md), [ADR-0004](../adr/0004-github-pages-deployment.md) | `.github/workflows/deploy.yml`, `index.html` | None (no automated test) | Implemented |
| NFR-02 | Allow content writes only for the signed-in owner. | Inferred from code (comment in auth.js) | [§8](../architecture/08-crosscutting-concepts.md), [ADR-0005](../adr/0005-in-place-editing-with-admin-mode.md) | `assets/js/auth.js` | None (no automated test) | Unverified |
| NFR-03 | Skip animations when the visitor asks for reduced motion. | Inferred from code | [§8](../architecture/08-crosscutting-concepts.md) | `assets/js/app.js` | None (no automated test) | Implemented |
| NFR-04 | Keep showing content and keep the page working when Firebase or GSAP fails to load. | Inferred from code | [§8](../architecture/08-crosscutting-concepts.md), [ADR-0003](../adr/0003-firebase-as-backend.md) | `assets/js/firebase-config.js`, `assets/js/app.js` | None (no automated test) | Implemented |

## Coverage summary

- Requirements: 15 in total, 11 FR and 4 NFR.
- With automated tests: 0 of 15.
- Implemented: 12. Partial: 2 (FR-02, FR-11). Unverified: 1 (NFR-02). Not implemented: 0.

## Gaps

### Requirements without automated tests

All 15 requirements have no automated test. The repository has no test runner or test files.

### Partial or unverified

- **FR-02:** The filter buttons exist, but `filterWork` in `assets/js/app.js` only resets the card display. Cards are not filtered by category.
- **FR-11:** The check runs in the browser only, and it reads the allow list from Firestore. Its result is cosmetic (see [risk R-06](../architecture/11-risks-and-technical-debt.md)).
- **NFR-02:** The Firestore and Storage rules are not in the repository, so write access cannot be verified.

### Documented or visible features missing from the code

- The "View All Work" link in `index.html` points to a placeholder and has no behaviour.
- The default project links are placeholders, and the contact link and social links in `index.html` are placeholders.
- The services section is static text in `index.html`. The experience entries are editable text fields, not cards.
