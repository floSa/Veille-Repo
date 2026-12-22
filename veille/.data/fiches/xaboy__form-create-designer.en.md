# xaboy/form-create-designer

> A visual Vue form designer generating JSON rules, in three UI variants.

## The problem
Coding every form and its validation by hand is slow and repetitive.

## What it actually does
A design component for Element Plus, Ant Design Vue or Vant (mobile).
Produces JSON-driven forms: more than 40 components, subforms, events, styles, validation, multilingual.
A separate AI assistant generates rules from natural language.

## How it is wired
```mermaid
flowchart TD
  PKG["package.json"] --> PNPM["pnpm-workspace.yaml"]
  PNPM --> EL["packages/element-ui"]
  PNPM --> ANT["packages/ant-design-vue"]
  PNPM --> VANT["packages/vant"]
  LERNA["lerna.json"] --> PNPM
```

## Trying it
```bash
npm install @form-create/designer@next
npm install @form-create/element-ui@next
npm install element-plus
```

## Cost and gotchas
A Vue application is required. The examples use the `@next` tag: pin the versions. Documentation in Chinese.

## What it is not
Not a backend for storing responses.
The AI assistant is a separate repository.

## Alternatives
None named in the README.

## For you
Keep an eye on it: useful for quickly building annotation or data entry interfaces in Vue, otherwise of no interest.
