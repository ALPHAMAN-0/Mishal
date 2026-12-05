# ADR-0003: Firebase as the backend

**Date**: unknown
**Status**: accepted
**Deciders**: repository maintainers
**Backfilled**: yes, reconstructed from the code on 2026-12-05. The original decision date is unknown; no dated file in the repository shows it.

## Context
The owner needs to sign in, edit content, upload a photo and reorder cards from the browser. The site has no server code. Content must survive a page reload and be shared by all visitors. The page must still work when no backend is configured.

## Decision
We use Firebase Auth, Firestore and Storage, called from the browser through the Firebase compat SDK. The settings live in `assets/js/firebase-config.js`. When the settings are placeholders, the site uses built-in defaults and makes no Firebase calls.

## Alternatives Considered
### Alternative 1: Own backend API with a database
- **Pros**: Full control of rules and data shape.
- **Cons**: A server to run, deploy and secure.
- **Why not**: (inferred) The repository has no server code and no hosting for one.

### Alternative 2: Headless content service (CMS)
- **Pros**: Editor UI and content API included.
- **Cons**: Another account, and the editing UI is not in this site.
- **Why not**: (inferred) The repository builds its own in-page editing, so a CMS editor would duplicate it.

### Alternative 3: Content in a JSON file in the repository
- **Pros**: No backend at all.
- **Cons**: Every edit needs a commit and a deploy.
- **Why not**: (inferred) Edits in the browser are a stated goal (see [ADR-0005](0005-in-place-editing-with-admin-mode.md)).

## Consequences
### Positive
- No server code to maintain.
- Login, storage and file upload come from one provider.
- Defaults keep the page usable without any configuration.

### Negative
- Access control depends on rules that are not in this repository.
- The site depends on a third-party service for editing.

### Risks
- If Firestore or Storage rules are loose, any visitor could change content. See [section 11](../architecture/11-risks-and-technical-debt.md), risk R-01.
- The compat SDK may need a migration later (inferred).
