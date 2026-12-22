# vuejs/vitepress

> **Static site generator** based on Vue and Vite, for writing documentation.

## The problem
Publishing clean documentation in Markdown otherwise requires assembling build tooling and a theme.

## What it actually does
The `bin/vitepress.js` command runs the code in `src/node`, which reads the configuration and builds the pages with Vite.
The code in `src/client` is served in the browser.
A default theme and a project template are included, with unit and end-to-end tests.

## How it is wired
```mermaid
flowchart TD
  BIN["bin/vitepress.js"] --> NOD["src/node"]
  DOCS["docs/config.ts"] --> NOD
  TPL["template/.vitepress/config.js"] --> NOD
  NOD --> CLI["src/client"]
  NOD --> SHA["src/shared/shared.ts"]
  CLI --> SHA
```

## Trying it
No command documented in the README; it points to vitepress.dev.

## Cost and gotchas
Free, under the MIT licence. You need Node; customising the theme assumes you know Vue.

## What it is not
Not a CMS or an application server: the output is static.
A spiritual successor to VuePress, without the README promising compatibility.

## Alternatives
- VuePress: the predecessor, to keep for a site already built with it.

## For you
Worth watching, as it is a reasonable option for documenting an internal project in Markdown, but MkDocs or a Python equivalent can spare you the Node toolchain.
