---
status: accepted
date: 2026-04-10
decision-makers: project maintainers
---

# Static site without a build step

## Context and Problem Statement

The site is one page with a stylesheet and a few browser scripts. The owner needs to change content in the browser, not in the code, once the site is live. Which technology should the front end use, and does it need a build?

## Decision Drivers

* Nothing to install or build before the site runs
* The owner edits content, not code
* Each script handles one concern

## Considered Options

* Static HTML, CSS and vanilla JavaScript, with no build step
* Framework with a build step (for example React or Next.js)
* Static site generator
* Bundled JavaScript modules

## Decision Outcome

Chosen option: "Static HTML, CSS and vanilla JavaScript, with no build step", because the page is small, has no routing, and the in-browser editing needs global functions called from inline `onclick` attributes. The repository has no package manifest, no bundler and no test runner, and the files in the repository are the published site (inferred: the goal is low setup cost).

### Consequences

* Good, because opening `index.html` runs the site, and any static host can serve it.
* Good, because there is no build output to keep in step with the source.
* Bad, because names are global and the script load order in `index.html` matters.
* Bad, because there is no type checking, linting or test runner.

### Confirmation

The repository root has no `package.json`, `go.mod`, `pyproject.toml` or `Cargo.toml`. `index.html` loads each script with a plain script tag in a fixed order. The scripts use no `import` or `export` statements.

## Pros and Cons of the Options

### Framework with a build step (for example React or Next.js)

* Good, because it has a component model, modules and test tooling.
* Bad, because it needs a package manifest, a build and a deploy step that runs the build.
* Neutral, because the page has no routing, so most of that tooling would add little (inferred).

### Static site generator

* Good, because it has templates and Markdown content files.
* Bad, because content edits would need a rebuild and a commit, not in-browser editing (inferred, see [ADR-0005](0005-in-place-editing-with-admin-mode.md)).

### Bundled JavaScript modules

* Good, because imports are explicit and names are not global.
* Bad, because it needs a bundler or native module loading with a longer load chain (inferred). The scripts rely on global functions called from `onclick` attributes in `index.html`.

## More Information

Backfilled on 2026-12-05 from the code and converted to MADR on 2026-12-06. Evidence: `index.html`, `assets/js/app.js`, `assets/js/auth.js`, `assets/js/drag-drop.js`, `assets/js/editor.js`, `assets/js/firebase-config.js`. The date is the earliest git evidence: the commit `a3c11a4` (2026-04-10), which adds these files. The original reasoning was not recorded; points marked (inferred) are reconstructed. Global names can clash as the code grows (see [arc42 §11](../02-arc42/11-risks-and-technical-debt.md)).
