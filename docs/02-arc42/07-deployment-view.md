# 7. Deployment view

The site is deployed by a GitHub Actions workflow to GitHub Pages. The picture is in [C4 Deployment](../03-c4-model/05-deployment.md).

## Build

Not applicable: there is no build. The files in the repository are served as they are. No package manager or bundler is used.

## Production

The workflow `.github/workflows/deploy.yml` runs on push to `main` and on manual dispatch.

Steps, in order:

1. Check out the repository (`actions/checkout@v4`).
2. Configure Pages (`actions/configure-pages@v5`).
3. Upload the artifact from the repository root (`actions/upload-pages-artifact@v3`, `path: '.'`).
4. Deploy to GitHub Pages (`actions/deploy-pages@v4`).

The job uses the `github-pages` environment. Its permissions are read on contents and write on Pages and on the OIDC token. The concurrency group `pages` queues deploys and does not cancel them.

Because the artifact is the whole repository root, every committed file there is published. That includes the root notes, the `.claude/` folder and the source image `image/IMG_9513.HEIC`. Whether the upload action excludes the `.git` folder is inferred from its default behaviour and was not checked (see [risk R-02](11-risks-and-technical-debt.md)).

## Environments

| Environment | How it is reached |
|-------------|-------------------|
| Production | GitHub Pages site for the repository. The URL is set by the `github-pages` environment, not written in the repository. |
| Local preview | `.claude/launch.json` starts a static file server on port 3000 for the repository root. The page also opens directly from `index.html` in a browser. |

The repository has no preview deployments and no staging environment.

## Configuration

| Environment variable | Purpose | Required |
|----------------------|---------|----------|
| None | The code reads no environment variables. | Not applicable |

Firebase settings are hard-coded in `assets/js/firebase-config.js`. Changing them means editing that file.

## Firebase rules

Firestore and Storage security rules are not in this repository. Where they are deployed, and whether they are current, cannot be checked from the repository.

**Evidence:** `.github/workflows/deploy.yml`, `.claude/launch.json`, `assets/js/firebase-config.js`, `image/IMG_9513.HEIC`
