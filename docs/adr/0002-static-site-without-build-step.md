# ADR-0002: Static site without a build step

**Date**: unknown
**Status**: accepted
**Deciders**: repository maintainers
**Backfilled**: yes, reconstructed from the code on 2026-12-05. The original decision date is unknown; no dated file in the repository shows it.

## Context
The site is one page with a stylesheet and a few scripts. The repository has no package manifest, no bundler and no test runner. `index.html` loads each script with a plain script tag, in a fixed order. The owner needs to edit content, not the code, once the site is live.

## Decision
We use static HTML, CSS and vanilla JavaScript. The files in the repository are the published site, with no build step. Each script handles one concern and exposes global functions.

## Alternatives Considered
### Alternative 1: Framework with a build step (for example React or Next.js)
- **Pros**: Component model, modules, tooling for tests.
- **Cons**: Needs a package manifest, a build and a deploy target that runs the build.
- **Why not**: (inferred) The page is small and has no routing, so the extra tooling adds little.

### Alternative 2: Static site generator
- **Pros**: Templates, content files in Markdown.
- **Cons**: Content edits would need a rebuild and a commit, not in-browser editing.
- **Why not**: (inferred) In-browser editing is a stated feature of the site (see [ADR-0005](0005-in-place-editing-with-admin-mode.md)).

### Alternative 3: Bundled JavaScript modules
- **Pros**: Clear imports and no global names.
- **Cons**: Needs a bundler or native module loading with a longer load chain.
- **Why not**: (inferred) The scripts rely on global functions called from inline `onclick` attributes in `index.html`.

## Consequences
### Positive
- Nothing to install or build. Opening `index.html` runs the site.
- Easy to host on any static host.

### Negative
- No modules, so names are global and load order matters.
- No type checking or linting.

### Risks
- Global names can clash as the code grows. The load order in `index.html` must stay correct.
