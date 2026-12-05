# 10. Quality requirements

The quality tree and the scenarios below use the ISO 25010 names. The requirement IDs point to the [traceability matrix](../05-rtm/README.md).

## Quality tree

```mermaid
flowchart LR
    q["Quality"]
    usa["Usability"]
    rel["Reliability"]
    sec["Security"]
    mnt["Maintainability"]
    acc["Accessibility (usability)"]
    q --> usa
    q --> rel
    q --> sec
    q --> mnt
    usa --> QS01["QS-01 owner edits in place"]
    usa --> QS03["QS-03 reduced motion"]
    rel --> QS02["QS-02 defaults when Firebase fails"]
    sec --> QS04["QS-04 writes rejected for visitors"]
    mnt --> QS05["QS-05 one script changes alone"]
    usa --> acc
```

## Quality scenarios

Each scenario is written as source, stimulus and response. The measure is the outcome to check. The repository states no numeric target, so each measure says that.

| ID | Quality | Scenario | Measure | Related requirement |
|----|---------|----------|---------|---------------------|
| QS-01 | Usability | The owner signs in, double-clicks a text field, edits it and sees a save confirmation. | Target not defined. The confirmation is shown after the write succeeds. | [FR-05, FR-06](../05-rtm/README.md#functional-requirements) |
| QS-02 | Reliability | Firebase is not configured, or a read fails. The visitor loads the page and sees skill and project cards. | Target not defined. The default cards are rendered. | [NFR-04](../05-rtm/README.md#non-functional-requirements) |
| QS-03 | Accessibility | A visitor with reduced motion enabled loads the page. | Target not defined. GSAP animations are skipped. | [NFR-03](../05-rtm/README.md#non-functional-requirements) |
| QS-04 | Security | A visitor without a login tries to write to Firestore or Storage. | Target not defined. The write is rejected by Firebase rules, which are not verifiable from this repository. | [NFR-02](../05-rtm/README.md#non-functional-requirements) |
| QS-05 | Maintainability | A developer changes one script. | Target not defined. Only that file and its callers change. No automated test checks this. | [NFR-01](../05-rtm/README.md#non-functional-requirements) |

**Evidence:** `assets/js/auth.js`, `assets/js/editor.js`, `assets/js/app.js`, `assets/js/firebase-config.js`, `.github/workflows/deploy.yml`
