# necolas/normalize.css

> **A CSS stylesheet that harmonises default styles across browsers, for web developers.**

## The problem
Browsers do not apply the same default styles.
A brute-force reset also removes useful values.

## What it actually does
The file keeps the good default settings and fixes known inconsistencies.
It covers many HTML elements, with comments explaining each rule.
It is distributed via npm, CDN or download.

## How it is wired
```mermaid
flowchart LR
  CSS["normalize.css"] --> PKG["package.json / npm"]
  CSS --> CDN["CDN"]
  T["test.html"] --> CSS
  PKG --> P["Projets"]
  CDN --> P
  P --> B["Navigateur"]
```

## Trying it
```bash
npm install --save normalize.css
```

## Cost and gotchas
Free. Some fields remain hard to style (search, checkboxes) despite the stylesheet.
The last push dates from June 2024.

## What it is not
Not a CSS framework: no grid or components.
Not a full reset either.

## Alternatives
None named in the README.

## For you
Skip it: a front-end detail, unrelated to data or MLOps work.
