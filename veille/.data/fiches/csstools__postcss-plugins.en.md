# csstools/postcss-plugins

> Monorepo of PostCSS plugins that make recent CSS compatible with older browsers.

## The problem
New CSS features are not understood everywhere, and rewriting them by hand is tedious.

## What it actually does
It provides CSS tokenizer and parsers, utilities, transformation plugins, Stylelint plugins and command-line tools. `postcss-preset-env` assembles them into a single configurable plugin.

## How it is wired
```mermaid
flowchart TD
  TOK["css-tokenizer"] --> PAR["css-parser-algorithms"]
  PAR --> MQ["media-query-list-parser"]
  PAR --> CALC["css-calc"]
  MQ --> PL["plugins/"]
  CALC --> PL
  PL --> PK["postcss-preset-env"]
  E2E["e2e"] --> PK
```

## Trying it
```js
const postcssPresetEnv = require('postcss-preset-env');
```
No shell command documented: install `postcss-preset-env` from npm then add it to the configuration.

## Cost and gotchas
Free, MIT-0. Remove autoprefixer, already included in the preset.

## What it is not
It is not a preprocessor like a separate language, and not all CSS features can be emulated.

## Alternatives
None named in the README.

## For you
Skip: front-end tooling, nothing to take from it for data or MLOps.
