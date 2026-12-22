# ant-design/ant-design

> **React component library** and design language for enterprise web applications.

## The problem
Building consistent tables, forms and date pickers by hand takes weeks.

## What it actually does
Ready-to-use React components in TypeScript: buttons, tables, selectors, drawers, alerts.
A configuration provider sets the CSS-in-JS theme and internationalisation.
You import from `antd` and pass props.

## How it is wired
```mermaid
flowchart TD
  dev(("Application Developer")) --> exports["components/index.ts"]
  exports --> provider["config-provider"]
  provider --> theme["cssinjs.js"]
  exports --> button["Button.tsx"]
  exports --> table["table"]
  provider --> appshell["App.tsx"]
```

## Trying it
```bash
npm install antd
```

## Cost and gotchas
Free under MIT. You need a React project; the "enterprise" look is strong and takes theming work to move away from.

## What it is not
Not a Python tool nor a no-code dashboard builder. Charts live in a separate project (Ant Design Charts).

## Alternatives
- ant-design/ant-design-pro: a fuller application template, if you need a base to start from.

## For you
A reasonable choice for an internal, table-heavy ML tool interface; unnecessary as long as Streamlit or Gradio are enough.
