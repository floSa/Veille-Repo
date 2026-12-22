# ant-design/pro-components

> **High-level React components** on top of Ant Design, for admin applications.

## The problem
Building business tables and forms with the basic components takes a lot of boilerplate.

## What it actually does
Exposes forms, fields, layout, tables and cards sharing a context and internationalisation, with demos, a documentation site and vitest tests.

## How it is wired
```mermaid
flowchart TD
  I["src/index.ts"] --> F["src/form"]
  I --> L["src/layout"]
  F --> FD["src/field"]
  F --> P["src/provider"]
  L --> P
  D["demos"] --> I
  S["site"] --> D
```

## Trying it
```bash
pnpm install @ant-design/pro-components
```

## Cost and gotchas
Fine customisation is difficult and the learning curve is significant, according to the README. Recent browsers only.

## What it is not
Not a replacement for Ant Design: it sits on top of it. Not usable outside React.

## Alternatives
No alternative named in the README.

## For you
Keep an eye on it: a useful shortcut for an MLOps console in React, of no interest if you stick with Streamlit or similar.
