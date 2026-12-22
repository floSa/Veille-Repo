# Euro-Office/web-apps

> **Web interface** of the text, spreadsheet and presentation editors of the Euro-Office server.

## The problem
A self-hosted document server needs customisable web editors without diverging from upstream.

## What it actually does
Builds the editing, saving and export interfaces, including PDF and Visio.
A theming system (`config.json`, LESS, logos) isolates the brand from the code.
Values follow the order environment variable, file, then default.
Translations on Hosted Weblate.

## How it is wired
```mermaid
flowchart TD
COM["apps/common"] --> DOC["apps/documenteditor"]
COM --> SH["apps/spreadsheeteditor"]
COM --> PR["apps/presentationeditor"]
COM --> PDF["apps/pdfeditor"]
TH["theme/euro-office"] --> COM
UT["test/unit-tests"] --> COM
```

## Trying it
```bash
cd build
npm install
PRODUCT_VERSION=9.3.2 BUILD_ROOT=/path/to/output THEME=euro-office node scripts/build-pipeline.js
```

## Cost and gotchas
`PRODUCT_VERSION` must match the SDK, otherwise the editor stays blank.
AGPL-3.0: a modified service exposed to the network must publish its sources.

## What it is not
Not the full suite: you need the Document Server.
The README documentation is partial and repetitive.

## Alternatives
None named in the README.

## For you
Watch only if you are looking for self-hosted office editing, since this repository is just the front end.
