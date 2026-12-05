# Requirements Traceability Matrix

These requirements were traced against commit `f56a519` on 2026-12-06. No requirements document exists in the repository: the README has a title and an architecture diagram only. The requirements below are inferred from the code and the markup in `index.html`. Every row has the source `Inferred from code`. IDs are never renumbered or reused.

**Status legend:** `Implemented` (code exists and does what the requirement says) · `Partial` (some of it exists) · `Not implemented` (stated but missing in code) · `Unverified` (code exists, but reading it cannot tell whether it works) · `Removed` (dropped, kept for history).

## Functional requirements

| ID | Requirement | Source | Design | Implementation | Verification | Status |
|----|-------------|--------|--------|----------------|--------------|--------|
| FR-01 | Show the portfolio sections: hero, selected work, services, skills, experience and contact. | Inferred from code | [§5](../02-arc42/05-building-block-view.md), [C4 L3](../03-c4-model/03-component.md) | `index.html`, `assets/css/style.css` | None (no automated test) | Implemented |
| FR-02 | Filter the work cards by category: All, Real Project and Exploration. | Inferred from code | [§5](../02-arc42/05-building-block-view.md), [R-08](../02-arc42/11-risks-and-technical-debt.md) | `index.html`, `assets/js/app.js` | None (no automated test) | Partial |
| FR-03 | Load projects and skills from Firestore, and show built-in defaults when Firebase is not set up or a collection is empty. | Inferred from code | [§6](../02-arc42/06-runtime-view.md), [ADR-0003](../04-adr/0003-firebase-as-backend.md) | `assets/js/app.js`, `assets/js/firebase-config.js` | None (no automated test) | Implemented |
| FR-04 | Show the services as an accordion where one item is open at a time. | Inferred from code | [§5](../02-arc42/05-building-block-view.md) | `index.html`, `assets/js/app.js` | None (no automated test) | Implemented |
| FR-05 | Let the owner log in and log out with email and password. | Inferred from code | [§6](../02-arc42/06-runtime-view.md), [ADR-0003](../04-adr/0003-firebase-as-backend.md) | `assets/js/auth.js`, `assets/js/firebase-config.js` | None (no automated test) | Implemented |
| FR-06 | Edit marked text fields in place in admin mode and save them to Firestore. | Inferred from code | [§6](../02-arc42/06-runtime-view.md), [ADR-0005](../04-adr/0005-in-place-editing-with-admin-mode.md) | `assets/js/editor.js` | None (no automated test) | Implemented |
| FR-07 | Upload a profile photo of up to 5 MB to Firebase Storage and store its URL. | Inferred from code | [§8](../02-arc42/08-crosscutting-concepts.md), [ADR-0003](../04-adr/0003-firebase-as-backend.md) | `assets/js/editor.js` | None (no automated test) | Implemented |
| FR-08 | Add, edit and delete skill and project cards in admin mode. Delete asks for confirmation. | Inferred from code | [§6](../02-arc42/06-runtime-view.md), [ADR-0005](../04-adr/0005-in-place-editing-with-admin-mode.md) | `assets/js/editor.js` | None (no automated test) | Implemented |
| FR-09 | Reorder skill and project cards by drag and drop, and save the order. | Inferred from code | [§6](../02-arc42/06-runtime-view.md), [C4 L3](../03-c4-model/03-component.md) | `assets/js/drag-drop.js`, `assets/js/app.js` | None (no automated test) | Implemented |
| FR-10 | Switch between light and dark theme, and remember the choice in the browser. | Inferred from code | [§5](../02-arc42/05-building-block-view.md), [C4 L2](../03-c4-model/02-container.md) | `assets/js/app.js`, `assets/css/style.css` | None (no automated test) | Implemented |
| FR-11 | Hide the admin button for visitors whose IP address is not on the allow list. | Inferred from code | [§8](../02-arc42/08-crosscutting-concepts.md), [ADR-0005](../04-adr/0005-in-place-editing-with-admin-mode.md) | `assets/js/app.js` | None (no automated test) | Partial |
| FR-12 | Show the profile photo in WebP, and fall back to PNG when WebP does not load. | Inferred from code | [§5](../02-arc42/05-building-block-view.md), [§8](../02-arc42/08-crosscutting-concepts.md) | `index.html`, `assets/images/` | None (no automated test) | Implemented |
| FR-13 | Show a short toast message after a save, delete, photo upload, order save or login. | Inferred from code | [§8](../02-arc42/08-crosscutting-concepts.md), [§6](../02-arc42/06-runtime-view.md) | `assets/js/app.js` (`showToast`), `assets/js/editor.js`, `assets/js/drag-drop.js`, `assets/js/auth.js` | None (no automated test) | Implemented |

## Non-functional requirements

| ID | Requirement | Source | Design | Implementation | Verification | Status |
|----|-------------|--------|--------|----------------|--------------|--------|
| NFR-01 | Run as static files with no build step, and publish on push to main. | Inferred from code | [§7](../02-arc42/07-deployment-view.md), [ADR-0002](../04-adr/0002-static-site-without-build-step.md), [ADR-0004](../04-adr/0004-github-pages-deployment.md) | `.github/workflows/deploy.yml`, `index.html` | None (no automated test) | Implemented |
| NFR-02 | Allow content writes only for the signed-in owner. | Inferred from code (comment in `auth.js`) | [§8](../02-arc42/08-crosscutting-concepts.md), [ADR-0005](../04-adr/0005-in-place-editing-with-admin-mode.md) | `assets/js/auth.js` | None (no automated test) | Unverified |
| NFR-03 | Skip animations when the visitor asks for reduced motion. | Inferred from code | [§8](../02-arc42/08-crosscutting-concepts.md) | `assets/js/app.js` | None (no automated test) | Implemented |
| NFR-04 | Keep showing content and keep the page working when Firebase or GSAP fails to load. | Inferred from code | [§8](../02-arc42/08-crosscutting-concepts.md), [ADR-0003](../04-adr/0003-firebase-as-backend.md) | `assets/js/firebase-config.js`, `assets/js/app.js` | None (no automated test) | Implemented |
| NFR-05 | Escape card text and links before they are placed in HTML. | Inferred from code | [§8](../02-arc42/08-crosscutting-concepts.md), [R-03](../02-arc42/11-risks-and-technical-debt.md), [R-04](../02-arc42/11-risks-and-technical-debt.md) | `assets/js/editor.js` | None (no automated test) | Partial |

## Coverage summary

- Requirements: 18 in total, 13 FR and 5 NFR.
- With an automated test: 0 of 18.
- Implemented: 14. Partial: 3 (FR-02, FR-11, NFR-05). Unverified: 1 (NFR-02). Not implemented: 0. Removed: 0.
- New IDs in this update: FR-12, FR-13, NFR-05.

## Gaps

### Requirements without automated tests

All 18 requirements have no automated test. The repository has no test runner and no test files.

### Partial or unverified

- **FR-02:** The filter buttons exist, but `filterWork` in `assets/js/app.js` only resets the card display. Cards are not filtered by category.
- **FR-11:** The check runs in the browser only, and it reads the allow list from Firestore. Its result is cosmetic (see [risk R-06](../02-arc42/11-risks-and-technical-debt.md)).
- **NFR-02:** The Firestore and Storage rules are not in the repository, so write access cannot be verified.
- **NFR-05:** Card text is escaped. The proficiency value (inserted into a `style` attribute) and the project links (scheme not checked) are not (see R-03 and R-04).

### Features visible in the page but not working

- The "View All Work" link in `index.html` points to a placeholder (`#`) and has no behaviour.
- The default project links are placeholders (`#`). The contact link and the social links in `index.html` are placeholders.
- The services section is static text in `index.html`. The experience entries are editable text fields, not cards.
