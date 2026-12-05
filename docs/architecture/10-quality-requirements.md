# 10. Quality requirements

## Quality tree

- Quality
  - Usability
    - Owner edits content in place
    - Visitors read a clear single page
  - Reliability
    - Page shows default content when Firebase fails
  - Performance
    - Static files, no build, no server round trips for the page itself
    - Images in several formats, with a fallback
  - Security
    - Admin controls shown only after login
    - Write permissions enforced by Firebase rules (not verifiable here)
  - Maintainability
    - One script per concern
    - No automated tests
  - Accessibility
    - Reduced motion respected
    - Alt text and labels present

Quality attributes are taken from the code. The repository states no numeric targets, so none are given here.

## Quality scenarios

| ID | Attribute | Scenario | Measure |
|----|-----------|----------|---------|
| QS-01 | Usability | The owner signs in, edits a text field and sees a save confirmation. | No target stated in the repository. Confirmation is shown after the write. |
| QS-02 | Reliability | Firebase is not configured or a read fails. The page still shows skills and projects. | Default cards are rendered. No target stated. |
| QS-03 | Accessibility | A visitor with reduced motion enabled loads the page. | GSAP animations are skipped. No target stated. |
| QS-04 | Security | A visitor without a login tries to write to Firestore. | Rejected by Firebase rules. Not verifiable from this repository. |
| QS-05 | Maintainability | A developer changes one script. | Only that file and its callers change. Not measured. No automated test checks this. |

Measures for QS-01 to QS-05 are (inferred) as the outcome to check. No numeric target is written in the repository.
