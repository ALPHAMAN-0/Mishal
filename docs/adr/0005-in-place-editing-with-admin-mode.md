# ADR-0005: In-place editing with a client-side admin mode

**Date**: unknown
**Status**: accepted
**Deciders**: repository maintainers
**Backfilled**: yes, reconstructed from the code on 2026-12-05. The original decision date is unknown; no dated file in the repository shows it.

## Context
The owner wants to change text, photo and cards without opening a code editor. Visitors must see only the public page. Firebase Auth already identifies the owner. Only the browser code is in this repository, so the edit controls and the permission checks are split between the page and the Firebase rules.

## Decision
We show the edit controls on the same page, in admin mode. Admin mode turns on when Firebase Auth reports a signed-in user. Double-click edits a marked field. Drag and drop reorders cards. The page only hides the controls. Firebase rules are meant to enforce writes.

## Alternatives Considered
### Alternative 1: Separate admin page
- **Pros**: Clear split between the public page and the editor.
- **Cons**: Duplicates layout and data code. Two pages to keep in step.
- **Why not**: (inferred) The code marks editable fields on the public page itself.

### Alternative 2: Server-side session and admin rendering
- **Pros**: Server can enforce access directly.
- **Cons**: Needs a server, which the repository does not have.
- **Why not**: (inferred) See [ADR-0002](0002-static-site-without-build-step.md).

### Alternative 3: Admin check by IP only
- **Pros**: No login.
- **Cons**: IP addresses are weak identity and change.
- **Why not**: (inferred) The code uses IP only to hide the button, and login for the real check.

## Consequences
### Positive
- The owner edits the page as it looks.
- One page serves both visitors and the owner, so no second site is needed.

### Negative
- The admin check on the page is not a security control.
- Every edit depends on Firestore and Storage rules, which are outside the repository.

### Risks
- If rules are missing, the controls would work for anyone who signs in with a valid account (see R-01). The IP gate adds only a display rule (see R-06).
