# 11. Risks and technical debt

Each item was seen in the code or the repository layout. The mitigations are suggestions.

| ID | Risk or debt | Evidence | Suggested mitigation |
|----|--------------|----------|----------------------|
| R-01 | High. Write permissions depend on Firestore and Storage rules that are not in the repository. If the rules are missing or loose, any visitor could change content. | `assets/js/auth.js` comment; no rules files in the repository. | Keep the rules in the repository and test them. Restrict writes to the owner's user id. |
| R-02 | High. The whole repository root is published to GitHub Pages. This includes the root notes, `.claude/` and the HEIC source image. | `.github/workflows/deploy.yml` (`path: '.'`). | Upload only a folder that holds the site, for example by copying the page and `assets/` into a separate folder before upload. |
| R-03 | Medium. Stored proficiency is placed into a style attribute without escaping or a number check. | `createSkillElement` in `assets/js/editor.js`. | Convert the value to a number and clamp it to 0 to 100 before use. |
| R-04 | Medium. Project demo and repo links are escaped as HTML, but a `javascript:` scheme is not blocked. | `createProjectElement` in `assets/js/editor.js`. | Allow only `https:` and `http:` URLs. |
| R-05 | Medium. Third-party scripts load without Subresource Integrity attributes. | Script and stylesheet tags in `index.html`. | Add `integrity` and `crossorigin` attributes, or self-host the files. |
| R-06 | Medium. The IP admin gate calls a public IP lookup API from every visitor's browser when an allow list exists. It is a display control only. | `checkIPAccess` in `assets/js/app.js`. | Treat it as cosmetic in the docs. Enforce access in Firebase rules if needed. |
| R-07 | Low. The debounce on text saves keeps only the last field. A second edit within 300 ms can drop the first one. | `debouncedSave` in `assets/js/editor.js`. | Keep a pending object of fields and write them together. |
| R-08 | Low. The filter buttons do not filter. `filterWork` only resets the card display, and it reads the deprecated global `event`. | `filterWork` in `assets/js/app.js`. | Implement the filter by the card category, and pass the event as a parameter. |
| R-09 | Low. Default content holds placeholder links (`#`) and a placeholder contact address. The social links point to home pages. | `defaultProjects` in `assets/js/app.js`, `index.html`. | Replace them with real links, or hide the empty ones. |
| R-10 | Debt. No automated tests, linter or build checks. Regressions are caught by hand only. | No test or lint files in the repository. | Add a small browser test for the main flows, once a test runner is chosen. |
| R-11 | Debt. Firebase compat API is used. It is a legacy-style API (inferred), and moving to the modular API means rewriting the calls. | `assets/js/firebase-config.js`, `index.html`. | Plan a move to the modular SDK when Firebase setup is final (inferred). |
| R-12 | Debt. The profile photo fallback is a 1.7 MB PNG, and a 1.2 MB HEIC source sits in the repository. | `assets/images/profile.png`, `image/IMG_9513.HEIC`. | Compress the fallback image. Keep the source image out of the published root. |
