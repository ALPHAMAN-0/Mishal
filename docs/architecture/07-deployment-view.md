# 7. Deployment view

## Build

Not applicable: there is no build. The files in the repository are served as they are. No package manager or bundler is used.

## Production

The GitHub Actions workflow `.github/workflows/deploy.yml` runs on push to main and on manual dispatch.

```mermaid
flowchart LR
    dev["Push to main branch"]
    actions["GitHub Actions deploy workflow"]
    artifact["Pages artifact built from path dot"]
    pages["GitHub Pages site"]
    visitor["Visitor browser"]
    dev --> actions
    actions --> artifact
    artifact --> pages
    visitor --> pages
```

Workflow steps, in order:

1. Check out the repository.
2. Configure Pages.
3. Upload the artifact from the repository root (`path: '.'`).
4. Deploy to GitHub Pages.

The job uses the `github-pages` environment. Its permissions are read on contents and write on Pages and on the OIDC token. Concurrency group `pages` queues deploys and does not cancel them.

Because the artifact is the whole repository root, every committed file there is published, including the root notes, the `.claude` folder and the HEIC source image. Whether the upload action excludes the `.git` folder is (inferred) from its default behaviour and was not checked.

## Local run

- The repository has no dev server. Opening `index.html` directly in a browser works.
- `.claude/launch.json` defines a preview configuration. It starts a static file server on port 3000 for the repository root.

## Environment variables

Not applicable: the code reads no environment variables. Firebase settings are hard-coded in `assets/js/firebase-config.js`.

## Firebase rules

Firestore and Storage security rules are not in this repository. Where they are deployed, and whether they are current, cannot be checked from the repository.
