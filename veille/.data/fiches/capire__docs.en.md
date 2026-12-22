# capire/docs

> **Official documentation** of SAP's Cloud Application Programming model, for CAP developers.

## The problem
An enterprise framework is unusable without up-to-date reference documentation.
Contributors need to preview it locally.

## What it actually does
Contains the main pages published on cap.cloud.sap.
The Markdown in the cds, guides, java, node.js and tools folders is rendered by VitePress.
A Vue theme customizes the display and a CDS playground runs examples in the browser.
Locally, the keys l then o open the page on localhost and then in VS Code.

## How it is wired
```mermaid
flowchart TD
PK["package.json"] --> CF[".vitepress/config.js"]
MN[".vitepress/menu.js"] --> CF
CD["cds/cdl.md"] --> MN
JV["java/index.md"] --> MN
CF --> TI[".vitepress/theme/index.ts"]
CF --> PI["cds-playground/index.js"]
```

## Trying it
```bash
git clone https://github.com/capire/docs
npm run setup
npm run start
```

## Cost and gotchas
Free; Node needed for local preview on port 5173.
SAP-specific pages are added at publication and are not all here.

## What it is not
Not the CAP framework itself.
Not the whole published site.

## Alternatives
None named in the README.

## For you
Skip unless on an SAP BTP assignment, as the material only serves CAP developers.
