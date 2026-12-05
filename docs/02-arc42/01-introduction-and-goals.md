# 1. Introduction and goals

The Portfolio Site is a one-page portfolio. It shows the owner's selected work, services, skills, experience and a contact call to action. After the owner signs in, the page shows edit controls, so the owner can change the marked text, the profile photo and the skill and project cards without a code change.

## Requirements overview

The key features below are listed in full in the [traceability matrix](../05-rtm/README.md) with their IDs.

- One page with sections for the hero, selected work, services, skills, experience and contact (FR-01).
- Work and skill cards load from Firebase. When Firebase is not set up, or a collection is empty, built-in default cards are shown (FR-03).
- Services shown as an accordion, where one item is open at a time (FR-04).
- Owner login and logout with email and password (FR-05).
- Admin mode: inline text editing, profile photo upload, add and delete cards, and drag-and-drop reordering (FR-06, FR-07, FR-08, FR-09).
- Light and dark theme, remembered in the browser (FR-10).

Sources: `index.html`, `assets/js/app.js`, `assets/js/auth.js`, `assets/js/editor.js`, `assets/js/drag-drop.js`.

In the current snapshot, `assets/js/firebase-config.js` still holds placeholder values. The site therefore runs in its default mode (inferred from the file, not from a deployed site).

## Quality goals

| Priority | Quality goal | Motivation | Requirement |
|----------|--------------|------------|-------------|
| 1 | Usability: the owner changes content in the browser, without a code change or a deploy. | Most of the code is the editing features (inferred from code size). | FR-06, FR-08, FR-09 |
| 2 | Maintainability: the site is simple to host and run, with no build step and no server. | No package manifest exists, and the workflow uploads the files as they are. | [NFR-01](../05-rtm/README.md#non-functional-requirements) |
| 3 | Reliability: the page still shows content when Firebase or GSAP is unavailable. | The code falls back to defaults and guards GSAP (inferred). | [NFR-04](../05-rtm/README.md#non-functional-requirements) |
| 4 | Security: only the signed-in owner can write content. | The auth module says that write rules are enforced by Firebase (inferred from the comment). The rules are not in the repository, so this is unverified. | [NFR-02](../05-rtm/README.md#non-functional-requirements) |
| 5 | Accessibility: motion respects the visitor's reduced-motion setting. | The code checks `prefers-reduced-motion` (inferred from code). | [NFR-03](../05-rtm/README.md#non-functional-requirements) |

The order of the goals is inferred from the amount of code given to each one. The repository states no numeric targets.

## Stakeholders

| Role | Expectation |
|------|-------------|
| Site owner | Keeps the content current, edits in the browser and controls the admin login. |
| Visitor | A fast, readable page on any device (viewport meta tag in `index.html`). |
| Maintainer | Simple code with no build tooling and a clear file layout. |

The repository names no other stakeholders.

**Evidence:** `index.html`, `assets/js/app.js`, `assets/js/auth.js`, `assets/js/editor.js`, `assets/js/drag-drop.js`, `assets/js/firebase-config.js`, `.github/workflows/deploy.yml`
