# KotatsuApp/website

> **Showcase and documentation site** for the Kotatsu reading app, built with VitePress.

## The problem
An app needs a site for its downloads, release notes and guides.

## What it actually does
VitePress with a custom Vue theme renders the Markdown pages.
Data files feed the download buttons, the changelogs and the translator list.
The configuration also generates the sharing images.

## How it is wired
```mermaid
flowchart TD
C1["config/index.ts"] --> T1["theme/index.ts"]
T1 --> T2["Layout.vue"]
T2 --> T3["Home.vue"]
T3 --> T4["DownloadButtons.vue"]
D1["release.data.ts"] --> T4
D2["changelogs.data.ts"] --> P3["download/index.md"]
```

## Trying it
No documented commands.

## Cost and gotchas
Archived repository, last push in November 2025.
GPL-3.0 must be respected if you reuse the theme.

## What it is not
Not the Kotatsu app.
The README contains only a title.

## Alternatives
None named in the README.

## For you
Skip, because it is an archived and undocumented site.
