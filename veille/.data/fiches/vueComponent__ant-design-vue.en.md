# vueComponent/ant-design-vue

> **Vue UI components** following Ant Design, for desktop management applications.

## The problem
Building a consistent enterprise interface component by component is slow.

## What it actually does
It provides a set of ready-to-use Vue components that share the design resources of Ant Design React.
Common utilities and theme, plus a documentation site with demos.

## How it is wired
```mermaid
flowchart TD
  U["components/_util"] --> C["components/"]
  T["components/theme"] --> C
  C --> B["antd-tools"]
  C --> S["site/"]
  P["plugin/"] --> S
  Ts["tests/"] --> C
```

## Trying it
```bash
npm install ant-design-vue --save
```

## Cost and gotchas
Free, MIT according to the README but not identified by GitHub. Requires a Vue project.

## What it is not
Not designed for mobile.
Not the official React version of Ant Design.

## Alternatives
undocumented

## For you
Worth watching: a reasonable choice for an internal model-monitoring console if your team writes Vue.
