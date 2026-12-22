# e18e/replacements.fyi

> **Web catalog** of npm packages replaceable by native or lighter alternatives.

## The problem
Obsolete npm dependencies weigh projects down without anyone noticing.

## What it actually does
Lets you search the replacements of the module replacements project.
Analyzes a `package.json` to spot the affected packages.
Also exposes an `llms.txt` route.
A SvelteKit site deployed on Cloudflare and tested with Playwright.

## How it is wired
```mermaid
flowchart TD
A1["+page.svelte"] --> B1["PackageSearch.svelte"]
A2["package-json/data.remote.ts"] --> B2["package-json-scan.ts"]
B2 --> B3["utils.ts"]
C1["vite.config.ts"] --> C2["wrangler.jsonc"]
C3["tests/app.e2e.ts"] --> A1
```

## Trying it
No documented command.

## Cost and gotchas
Free, no account.
The data comes from the module replacements repository: corrections are made there.

## What it is not
Not an automatic fixing tool.
Only concerns npm.

## Alternatives
None named in the README.

## For you
Worth watching if you maintain a JavaScript front end, to prune dependencies; useless for Python.
