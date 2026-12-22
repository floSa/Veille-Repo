# sindresorhus/eslint-plugin-unicorn

> **More than 300 additional ESLint rules** for JavaScript and TypeScript projects.

## The problem
ESLint's core rules let through clumsy code and inconsistent styles.

## What it actually does
Adds rules, many of them auto-fixable, with `recommended` and `unopinionated` presets.
Some also target CSS, HTML, JSON, Markdown, TOML and YAML with the matching language plugin.

## How it is wired
```mermaid
flowchart TD
  idx["index.js"] --> cfg["configs/flat-config-base.js"]
  idx --> rules["rules"]
  rules --> utils["rules/utils"]
  rules --> fix["rules/fix"]
  gen["scripts/create-rule.js"] --> tpl["scripts/template"]
  test["test"] --> rules
```

## Trying it
```bash
npm install --save-dev eslint eslint-plugin-unicorn
```

## Cost and gotchas
Requires ESLint 10.4 or later, flat config and ESM. The preset is strict and can produce many warnings.

## What it is not
It is not a formatter or a Python analyser.
The project does not accept pull requests.

## Alternatives
XO: a lint tool that already includes this plugin.

## For you
Skip if your code is in Python; worth remembering only for a TypeScript front end.
