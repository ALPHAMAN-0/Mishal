# ADR-0001: Record architecture decisions

**Date**: 2026-12-05
**Status**: accepted
**Deciders**: repository maintainers
**Backfilled**: yes, reconstructed from the code on 2026-12-05. The original decision date is unknown; 2026-12-05 is the date of the earliest evidence, which is this docs set.

## Context
The site has no written record of why it is built the way it is. The choices (static files, Firebase, GitHub Pages, admin mode) are visible in the code but not explained. New contributors and the owner would have to reconstruct the reasons each time. Decisions made later could also contradict earlier ones without anyone noticing.

## Decision
We record each architecture decision as a short ADR in `docs/adr/`, using the Nygard format. Each ADR has a status and a date, and accepted ADRs are never rewritten. A changed decision gets a new ADR that supersedes the old one.

## Alternatives Considered
### Alternative 1: No written decisions
- **Pros**: No upkeep. Fewer files.
- **Cons**: Reasons are lost. Reviewers must guess the intent of each choice.
- **Why not**: The repository is small, but the choices are not obvious from the code (inferred).

### Alternative 2: One long architecture document with no decision log
- **Pros**: One file to read.
- **Cons**: Decisions and their reasons are mixed with the description. Changes are hard to see in review.
- **Why not**: Separate short ADRs keep each decision easy to find and to supersede (inferred).

## Consequences
### Positive
- Each decision has a place, a status and a reason.
- Reviewers can see when a decision changes.

### Negative
- Every new architectural decision needs an extra file in the same pull request.

### Risks
- ADRs go stale if contributors skip them. The docs rules in [docs/README.md](../README.md) ask for them in the same pull request as the code change.
