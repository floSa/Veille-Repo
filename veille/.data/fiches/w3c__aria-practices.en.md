# w3c/aria-practices

> **Official guide to accessible WAI-ARIA patterns**, with examples for web developers.

## The problem
Making an interactive component accessible to keyboards and screen readers is easy to get wrong.

## What it actually does
Publishes the APG: for each pattern, a page of rules and HTML, CSS and JavaScript examples.
Each example is verified by tests.
HTML, CSS and JavaScript linters are mandatory for contributing.

## How it is wired
```mermaid
flowchart TD
  PKG["package.json"] --> RSP["respec-config.js"]
  RSP --> PAT["content/patterns"]
  ARIA["common/script/aria.js"] --> PAT
  PAT --> TST["test/tests"]
  TST --> UT["test/util assertions"]
  PKG --> LNK["scripts/link-checker.js"]
```

## Trying it
```bash
npm install
npm run lint:html
npm test
```

## Cost and gotchas
Nothing to install to read the guide online. Contributions require Node.js and a JDK.
The tests open several browser windows.

## What it is not
It is not a component library to import.

## Alternatives
None named in the README.

## For you
Keep it as a reference if you build a demo interface or a dashboard, as it is the W3C source.
