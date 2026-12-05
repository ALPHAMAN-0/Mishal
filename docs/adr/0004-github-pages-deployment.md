# ADR-0004: Deploy to GitHub Pages with GitHub Actions

**Date**: unknown
**Status**: accepted
**Deciders**: repository maintainers
**Backfilled**: yes, reconstructed from the code on 2026-12-05. The original decision date is unknown; no dated file in the repository shows it.

## Context
The site is static, so it needs only a static host. The code lives on GitHub. The repository already has a workflow file for Pages. The owner wants a push to main to publish the site without extra steps.

## Decision
We publish the site to GitHub Pages with the workflow in `.github/workflows/deploy.yml`. It runs on push to main and on manual dispatch. It uploads the repository root as the Pages artifact.

## Alternatives Considered
### Alternative 1: Manual upload or a copy of the site to another branch
- **Pros**: No workflow file.
- **Cons**: Extra steps for every change, and easy to forget.
- **Why not**: (inferred) The workflow exists, so automation was chosen.

### Alternative 2: Other static hosts (for example Netlify or Vercel)
- **Pros**: Preview deployments and custom configuration.
- **Cons**: Another account and another place for settings.
- **Why not**: (inferred) The repository holds no configuration for another host.

## Consequences
### Positive
- Push to main publishes the site.
- Pages permissions are limited in the workflow file.

### Negative
- The upload takes the repository root, so every committed file there is published.

### Risks
- Notes, the `.claude` folder and the source image are published with the site. See [section 11](../architecture/11-risks-and-technical-debt.md), risk R-02.
