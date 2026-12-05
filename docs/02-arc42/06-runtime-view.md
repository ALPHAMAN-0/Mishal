# 6. Runtime view

Three scenarios cover the main flows. The participants use the names from [C4 Level 3](../03-c4-model/03-component.md).

## Scenario A: page load

A visitor opens the page. When Firebase is set up, the App Module reads the content from Firestore. When Firebase is not set up, it renders the built-in defaults instead.

```mermaid
sequenceDiagram
    participant V as Visitor browser
    participant A as App Module
    participant F as Firestore
    participant I as IP lookup API
    V->>A: DOMContentLoaded fires
    A->>A: initTheme, initAuth, initDragDrop, initEditor
    A->>F: read content document main
    A->>F: read skills ordered by order field
    A->>F: read projects ordered by order field
    A->>F: read settings document order
    A->>F: read settings document access
    F-->>A: allowed IP list, if present
    A->>I: request visitor IP
    I-->>A: IP address
    A->>A: hide admin button when IP is not allowed
```

Notes:

- The IP lookup runs only when the access document holds a non-empty IP list (`checkIPAccess`).
- If a read fails, the code logs a warning. Skills and projects then fall back to the defaults (`renderDefaultSkills`, `renderDefaultProjects`).
- If the skills or projects collection is empty, the defaults are shown too.
- The saved theme is applied in the `DOMContentLoaded` handler (`initTheme`), not before it.

**Evidence:** `assets/js/app.js` (`DOMContentLoaded` handler, `loadPortfolioData`, `checkIPAccess`)

## Scenario B: owner signs in and edits a text field

```mermaid
sequenceDiagram
    participant O as Site owner
    participant AU as Auth Module
    participant FA as Firebase Auth
    participant ED as Editor Module
    participant FS as Firestore
    O->>AU: submits login form
    AU->>FA: sign in with email and password
    FA->>AU: auth state changed with user
    AU->>AU: enterAdminMode adds admin-mode class to body
    O->>ED: double-clicks an editable field
    ED->>ED: startEditing replaces the text with an input
    O->>ED: presses Enter or leaves the field
    ED->>ED: debouncedSave waits 300 ms
    ED->>FS: merge field into content document main
    FS-->>ED: write confirmed
    ED->>O: shows Saved toast
```

Notes:

- Login errors are mapped to short messages for three Firebase error codes (unknown user, wrong password, too many attempts). Other errors show "Invalid credentials".
- Escape cancels an edit. Enter saves a single-line field. A multi-line field is a textarea when the text is longer than 60 characters.
- An empty edit keeps the old text.
- Each save writes one field, because the debounce keeps only the last call (see [risk R-07](../02-arc42/11-risks-and-technical-debt.md)).

**Evidence:** `assets/js/auth.js` (`handleLoginSubmit`, `enterAdminMode`), `assets/js/editor.js` (`startEditing`, `debouncedSave`)

## Scenario C: owner reorders cards

```mermaid
sequenceDiagram
    participant O as Site owner
    participant DD as Drag and Drop Module
    participant FS as Firestore
    O->>DD: starts dragging a card
    DD->>DD: dragover moves the card in the page
    O->>DD: drops the card
    DD->>FS: merge the card id list into settings document order
    FS-->>DD: write confirmed
    DD->>O: shows Order saved toast
```

Notes:

- The new order is written on drop. The DOM order is not saved until then.
- The order is read back on the next page load by `applyOrder` in `assets/js/app.js`.
- Only admin mode enables dragging. Cards get `draggable="true"` when admin mode starts.

**Evidence:** `assets/js/drag-drop.js` (`initContainer`, `saveOrder`), `assets/js/app.js` (`applyOrder`)
