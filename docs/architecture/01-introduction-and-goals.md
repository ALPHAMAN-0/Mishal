# 1. Introduction and goals

## Purpose

The repository holds a single-page portfolio website. It shows the owner's selected work, services, skills, experience and a contact call to action. After the owner signs in, the browser shows edit controls. The owner can change the marked text fields, the profile photo, and the skill and project cards without a code change.

## Key features

- One page with sections for the hero, selected work, services, skills, experience and contact (`index.html`).
- Skill and project cards load from Firebase. When Firebase is not set up, built-in default cards are shown (`assets/js/app.js`).
- Admin mode after email and password login: inline text editing, profile photo upload, add and delete cards, and drag-and-drop reordering (`assets/js/auth.js`, `assets/js/editor.js`, `assets/js/drag-drop.js`).
- Light and dark theme, remembered in the browser (`assets/js/app.js`).
- Load and scroll animations with GSAP and ScrollTrigger (`assets/js/app.js`).

In the current snapshot, `assets/js/firebase-config.js` still holds placeholder values. The site therefore runs in its default mode.

## Quality goals

| Priority | Goal | Evidence |
|----------|------|----------|
| 1 | The owner changes content in the browser, without a code change or a deploy. | `assets/js/editor.js`, `assets/js/drag-drop.js`, `data-field` markers in `index.html` |
| 2 | The site is simple to host and run: no build step and no server. | No package manifest in the repository, `.github/workflows/deploy.yml` |
| 3 | The page still shows content when Firebase or GSAP is unavailable. | `assets/js/app.js` default rendering and GSAP guard, `assets/js/firebase-config.js` configuration check |
| 4 | Motion respects the visitor's reduced-motion setting. | `assets/js/app.js` (`prefers-reduced-motion` check) |

The order of the goals is (inferred) from the amount of code given to each one.

## Stakeholders

| Role | Concern |
|------|---------|
| Site owner | Keeps the content current, edits in the browser, controls admin login. |
| Visitors | A fast, readable page on any device (viewport meta tag in `index.html`). |
| Maintainers | Simple code with no build tooling and a clear file layout. |

The repository does not name other stakeholders.
