---
status: accepted
date: 2026-04-10
decision-makers: project maintainers
---

# In-place editing with a client-side admin mode

## Context and Problem Statement

The owner wants to change text, the photo and the cards without opening a code editor. Visitors must see only the public page. Firebase Auth already identifies the owner. Only browser code is in this repository, so the edit controls and the permission checks are split between the page and the Firebase rules. How should the owner edit the live page?

## Decision Drivers

* The owner edits the page as it looks
* Visitors see only the public page
* Edits must be permitted only for the signed-in owner

## Considered Options

* Edit controls on the same page, shown in a client-side admin mode turned on by login
* Separate admin page
* Server-side session and admin rendering
* Admin check by IP address only

## Decision Outcome

Chosen option: "Edit controls on the same page, shown in a client-side admin mode turned on by login", because the code marks the editable fields on the public page itself, so one page serves visitors and the owner. Admin mode turns on when Firebase Auth reports a signed-in user. Double-click edits a marked field, and drag and drop reorders cards. The page only hides the controls; Firebase rules are meant to enforce writes.

### Consequences

* Good, because the owner edits the page as it looks, and no second site is needed.
* Good, because visitors who are not signed in never see the edit controls.
* Bad, because the admin check in the page is not a security control.
* Bad, because every edit depends on Firestore and Storage rules that are outside the repository (see [arc42 §11](../02-arc42/11-risks-and-technical-debt.md), R-01).

### Confirmation

`assets/js/auth.js` (`onAuthStateChanged`, `enterAdminMode`) adds the `admin-mode` class to `body`. `index.html` marks the controls with the `admin-only` class and the fields with `editable` and `data-field`. The code comment in `auth.js` says that Firestore and Storage rules enforce real permissions; those rules are not in the repository.

## Pros and Cons of the Options

### Separate admin page

* Good, because the split between the public page and the editor is clear.
* Bad, because the layout and data code would be duplicated and two pages kept in step.
* Neutral, because the code marks editable fields on the public page itself (inferred reason for not choosing it).

### Server-side session and admin rendering

* Good, because the server can enforce access directly.
* Bad, because it needs a server, which the repository does not have (see [ADR-0002](0002-static-site-without-build-step.md)).

### Admin check by IP address only

* Good, because there is no login.
* Bad, because IP addresses are weak identity and change. The code uses the IP check only to hide the button (inferred reason for not choosing it), and uses login for the real check.

## More Information

Backfilled on 2026-12-05 from the code and converted to MADR on 2026-12-06. Evidence: `assets/js/auth.js`, `assets/js/editor.js`, `assets/js/drag-drop.js`, `assets/js/app.js` (`checkIPAccess`), `index.html`. The date is the earliest git evidence: the commit `a3c11a4` (2026-04-10), which adds these files. The original reasoning was not recorded; points marked (inferred) are reconstructed. The IP gate is a display rule only (see [arc42 §11](../02-arc42/11-risks-and-technical-debt.md), R-06).
