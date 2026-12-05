---
status: accepted
date: 2026-04-10
decision-makers: project maintainers
---

# Deploy to GitHub Pages with GitHub Actions

## Context and Problem Statement

The site is static, so it needs only a static host. The code lives on GitHub. The owner wants a push to main to publish the site without extra steps. Where and how should the site be published?

## Decision Drivers

* A push to main publishes the site
* No extra steps for the owner
* No account or settings outside GitHub

## Considered Options

* GitHub Pages, published by a GitHub Actions workflow on push to main
* Manual upload, or a copy of the site to another branch
* Other static hosts (for example Netlify or Vercel)

## Decision Outcome

Chosen option: "GitHub Pages, published by a GitHub Actions workflow on push to main", because the workflow file already exists, it runs on push to main and on manual dispatch, and it uploads the repository root as the Pages artifact.

### Consequences

* Good, because a push to main publishes the site.
* Good, because the Pages permissions are limited in the workflow file (`contents: read`, `pages: write`, `id-token: write`).
* Bad, because the upload takes the repository root, so every committed file there is published, including notes, the `.claude` folder and the source image (see [arc42 §11](../02-arc42/11-risks-and-technical-debt.md), R-02).

### Confirmation

`.github/workflows/deploy.yml` runs on `push` to `main` and on `workflow_dispatch`. Its upload step uses `path: '.'`.

## Pros and Cons of the Options

### Manual upload, or a copy of the site to another branch

* Good, because it needs no workflow file.
* Bad, because every change needs an extra step, and that step is easy to forget (inferred).

### Other static hosts (for example Netlify or Vercel)

* Good, because they offer preview deployments and custom configuration.
* Bad, because they need another account and another place for settings. The repository holds no configuration for them (inferred).

## More Information

Backfilled on 2026-12-05 from the code and converted to MADR on 2026-12-06. Evidence: `.github/workflows/deploy.yml`. The date is the earliest git evidence: the commit `a3c11a4` (2026-04-10), which adds the workflow. The original reasoning was not recorded; points marked (inferred) are reconstructed.
