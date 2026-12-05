# C4 Deployment: Publishing the Portfolio Site

This supplementary diagram shows where the files live and how they reach visitors. It is drawn from the deploy workflow only. Firebase rules and project settings are not in the repository, so the Firebase node shows the services and nothing more.

```mermaid
flowchart TB
    owner(["<b>Site owner</b><br/>[Person]<br/>Pushes commits to main"])
    visitor(["<b>Visitor</b><br/>[Person]"])
    subgraph gh ["GitHub [Deployment node: hosted service]"]
        repo["<b>Repository</b><br/>[Container: Git]<br/>Branch main, all files at the root"]
        wf["<b>Deploy workflow</b><br/>[Container: GitHub Actions]<br/>Uploads the repository root as the Pages artifact"]
        pages["<b>GitHub Pages site</b><br/>[Container: GitHub Pages]<br/>Serves the published files"]
    end
    subgraph fbnode ["Firebase project [Deployment node: hosted service]"]
        fb[("<b>Firebase</b><br/>[Container: Auth, Firestore, Storage]<br/>Login, content and photo")]
    end

    owner -->|"Pushes to main using<br/>[git over HTTPS]"| repo
    repo -->|"Starts on push to main using<br/>[GitHub Actions]"| wf
    wf -->|"Deploys the artifact using<br/>[actions/deploy-pages]"| pages
    visitor -->|"Reads the site using<br/>[HTTPS]"| pages
    owner -->|"Signs in and edits content using<br/>[Firebase SDK over HTTPS]"| fb
    visitor -->|"Reads content using<br/>[Firebase SDK over HTTPS]"| fb

    classDef c4person fill:#08427b,stroke:#052e56,color:#ffffff
    classDef c4container fill:#438dd5,stroke:#2e6295,color:#ffffff
    class owner,visitor c4person
    class repo,wf,pages,fb c4container
    style gh fill:none,stroke:#444444
    style fbnode fill:none,stroke:#444444
```

Build: none. The files in the repository are the site. Local preview uses a static server on port 3000 (see [arc42 §7](../02-arc42/07-deployment-view.md)).

**Evidence:** `.github/workflows/deploy.yml`, `.claude/launch.json`, `assets/js/firebase-config.js`
