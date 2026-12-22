# DavidAnson/markdownlint

> **Style checker** for Markdown files, with configurable rules, in Node.js.

## The problem
Markdown allows several styles and some constructs render badly depending on the engine. Without checks, documentation becomes inconsistent.

## What it actually does
Parses the text with `micromark` (CommonMark and GFM) and reports deviations from numbered rules MD001 to MD060. Configuration by object or JSON file, HTML comments to disable locally, custom rules. Asynchronous, synchronous and promise-based API.

## How it is wired
```mermaid
flowchart TD
  helpers["helpers/helpers.cjs"] --> lib["lib/ moteur et règles"]
  styleN["style/ presets"] --> lib
  schema["schema/"] --> dts["lib/configuration.d.ts"]
  test["test/"] --> lib
  demo["demo/"] --> lib
  docb["doc-build/build-rules.mjs"] --> doc["doc/"]
```

## Trying it
```bash
npm install markdownlint --save-dev
```

## Cost and gotchas
Free. This package is the library: for the command line, take a companion tool. All rules are enabled by default, which produces a lot of noise at first.

## What it is not
It is not a command-line tool, nor a spelling or content checker. Inline directives are not supported.

## Alternatives
- DavidAnson/markdownlint-cli2: command line by the same author, pre-commit compatible.
- igorshubovych/markdownlint-cli: another command-line interface.
- markdownlint/markdownlint: the original Ruby version.

## For you
Adopt it via markdownlint-cli2 in pre-commit or CI: it keeps an ML repository's READMEs and notes clean effortlessly.
