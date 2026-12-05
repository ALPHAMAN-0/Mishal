---
status: accepted
date: 2026-04-10
decision-makers: project maintainers
---

# Firebase as the backend

## Context and Problem Statement

The owner needs to sign in, edit content, upload a photo and reorder cards from the browser. The site has no server code. Content must survive a page reload and be shared by all visitors, and the page must still work when no backend is configured. Which backend should hold the login, the content and the images?

## Decision Drivers

* Owner login and content writes from the browser
* No server to run or deploy
* The page still works without any configuration

## Considered Options

* Firebase Auth, Firestore and Storage, used from the browser through the compat SDK
* Own backend API with a database
* Headless content service (CMS)
* Content in a JSON file in the repository

## Decision Outcome

Chosen option: "Firebase Auth, Firestore and Storage, used from the browser through the compat SDK", because it gives login, storage and file upload from one provider, and the repository has no server code to host an API. The settings live in `assets/js/firebase-config.js`. When the settings are placeholders, the site uses built-in defaults and makes no Firebase calls.

### Consequences

* Good, because there is no server code to maintain.
* Good, because login, storage and file upload come from one provider.
* Good, because the defaults keep the page usable without any configuration.
* Bad, because access control depends on Firestore and Storage rules that are not in this repository (see [arc42 §11](../02-arc42/11-risks-and-technical-debt.md), R-01).
* Bad, because editing depends on a third-party service.

### Confirmation

`index.html` loads the Firebase 11.6.0 compat scripts. `assets/js/firebase-config.js` is the only file that calls `firebase.initializeApp`. `isFirebaseConfigured()` checks for the `YOUR_` placeholder prefix. The rules files are not in the repository, so their content cannot be confirmed here.

## Pros and Cons of the Options

### Own backend API with a database

* Good, because it gives full control of rules and the data shape.
* Bad, because it needs a server to run, deploy and secure.
* Neutral, because the repository has no server code and no hosting for one (inferred).

### Headless content service (CMS)

* Good, because it includes an editor UI and a content API.
* Bad, because it adds another account, and the editing UI is already built into this site (inferred).

### Content in a JSON file in the repository

* Good, because there is no backend at all.
* Bad, because every edit needs a commit and a deploy (inferred, see [ADR-0005](0005-in-place-editing-with-admin-mode.md)).

## More Information

Backfilled on 2026-12-05 from the code and converted to MADR on 2026-12-06. Evidence: `assets/js/firebase-config.js`, `assets/js/auth.js`, `assets/js/app.js`, `assets/js/editor.js`, `assets/js/drag-drop.js`, `index.html`. The date is the earliest git evidence: the commit `a3c11a4` (2026-04-10), which adds these files. The original reasoning was not recorded; points marked (inferred) are reconstructed. If Firestore or Storage rules are loose, any visitor could change content (see [arc42 §11](../02-arc42/11-risks-and-technical-debt.md), R-01). The compat SDK may need a migration later (inferred, R-11).
