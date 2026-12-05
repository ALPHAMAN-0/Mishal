# 6. Runtime view

Three scenarios cover the main flows. Each one names the code that runs.

## Scenario A: page load with Firebase configured

When Firebase is set up, startup reads the content from Firestore. When Firebase is not set up, the page renders the built-in defaults instead.

```mermaid
sequenceDiagram
    participant V as Visitor browser
    participant A as app.js
    participant F as Firestore
    participant I as IP lookup API
    V->>A: DOMContentLoaded fires
    A->>A: initTheme and initAuth and initDragDrop and initEditor
    A->>F: read content document
    A->>F: read skills ordered by order field
    A->>F: read projects ordered by order field
    A->>F: read order document
    A->>F: read access document
    F-->>A: allowed IP list if present
    A->>I: request visitor IP
    I-->>A: IP address
    A->>A: hide admin button when IP is not allowed
```

Notes:
- The IP lookup runs only when the access document holds a non-empty IP list.
- If a read fails, the code logs a warning. Skills and projects then fall back to the defaults.

## Scenario B: owner signs in and edits a text field

```mermaid
sequenceDiagram
    participant O as Owner
    participant AU as auth.js
    participant FA as Firebase Auth
    participant ED as editor.js
    participant FS as Firestore
    O->>AU: submits login form
    AU->>FA: sign in with email and password
    FA->>AU: auth state changed with user
    AU->>AU: enterAdminMode adds admin-mode class to body
    O->>ED: double-clicks an editable field
    ED->>ED: startEditing replaces text with an input
    O->>ED: presses Enter or leaves the field
    ED->>ED: debouncedSave waits 300 ms
    ED->>FS: merge field into content document
    FS-->>ED: write confirmed
    ED->>O: shows Saved toast
```

Notes:
- Login errors are mapped to short messages for three Firebase error codes (unknown user, wrong password, too many attempts). Other errors show "Invalid credentials".
- Escape cancels an edit. Enter saves a single-line field.
- Each save writes only one field, because the debounce keeps only the last call.

## Scenario C: owner reorders cards

```mermaid
sequenceDiagram
    participant O as Owner
    participant DD as drag-drop.js
    participant FS as Firestore
    O->>DD: starts dragging a card
    DD->>DD: dragover moves the card in the page
    O->>DD: drops the card
    DD->>FS: merge the card id list into the order document
    FS-->>DD: write confirmed
    DD->>O: shows Order saved toast
```

Notes:
- The new order is written on drop. The DOM order is not saved until then.
- Order is read back on the next page load by `applyOrder` in `assets/js/app.js`.
