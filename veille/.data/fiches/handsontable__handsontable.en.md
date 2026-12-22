# handsontable/handsontable

> Spreadsheet-like **JavaScript data grid** for data entry and editing in web applications.

## The problem
Providing Excel-like input in the browser takes a long time to develop.

## What it actually does
Sorting, filters, validation, 400 formulas via HyperFormula, virtualization, Excel export and copy-paste.
React, Angular and Vue 3 adapters.
Also provides resources for code assistants, including a documentation MCP server.

## How it is wired
```mermaid
flowchart TD
  C["handsontable/src"] --> R["react-wrapper"]
  C --> A["angular-wrapper"]
  C --> V["vue3"]
  B["handsontable/.config"] --> C
  C --> E["tests/e2e"]
  C --> D["docs/content"]
```

## Trying it
```bash
npm install handsontable
claude mcp add --transport http handsontable-docs https://docs-assistant.handsontable.com/mcp
```

## Cost and gotchas
The `non-commercial-and-evaluation` key covers evaluation and non-commercial use; commercial use requires a paid license.

## What it is not
Not a full spreadsheet nor free software in the classic sense.
Not a Python component.

## Alternatives
not documented

## For you
Watch: handy for a data annotation or correction interface, but the commercial cost weighs.
