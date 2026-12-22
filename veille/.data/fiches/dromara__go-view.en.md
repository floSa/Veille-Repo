# dromara/go-view

> **Low-code editor** for large-screen dashboards in Vue 3, documentation in Chinese.

## The problem
Composing visualization screens by hand with a charting library is slow.

## What it actually does
Assembles ECharts and VChart charts, text, images, lists and decorations by drag and drop.
Branches `master` (front end only) and `master-fetch` (with requests to the backend).
Request configuration, data filters and events.

## How it is wired
```mermaid
flowchart TD
  MAIN["src/main.ts"] --> APP["src/App.vue"]
  APP --> VIEWS["src/views"]
  VIEWS --> PKG["src/packages"]
  VIEWS --> STORE["src/store"]
  SET["src/settings"] --> VIEWS
  PKG --> STORE
```

## Trying it
```shell
pnpm install
pnpm dev
pnpm run build
```

## Cost and gotchas
Free, Node 16.14 recommended. The backend is a separate project on Gitee, where the most recent code is also published.

## What it is not
Not a BI tool connected to your warehouses by default.
Only Chrome and Edge are tested.

## Alternatives
Not documented in the README.

## For you
Worth watching if you need to display indicators on a large screen, the Chinese documentation remaining a hurdle.
