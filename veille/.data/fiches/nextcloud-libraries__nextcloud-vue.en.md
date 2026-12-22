# nextcloud-libraries/nextcloud-vue

> **Vue component kit** for building Nextcloud applications.

## The problem
Otherwise every Nextcloud application would have to redo its buttons, lists and navigation its own way.

## What it actually does
Exports the `Nc*` components, composables and functions from `src/index.ts`.
Handles translations, with unit and Playwright tests.
v9 targets Vue 3 and Nextcloud 31+, v8 Vue 2.

## How it is wired
```mermaid
flowchart TD
  A["src/index.ts"] --> B["NcButton.vue"]
  A --> C["NcActions.vue"]
  A --> D["NcSelect.vue"]
  C --> E["utils/focusTrap.ts"]
  D --> F["src/l10n.ts"]
  G["styleguide.config.cjs"] --> A
```

## Trying it
```bash
npm i @nextcloud/vue@next
npm ci
npm run styleguide
```

## Cost and gotchas
Free. The README header states AGPL-3.0, to be checked before use; `npm link` is discouraged.

## What it is not
It is not a generic interface kit: it is tailored to Nextcloud.
Old versions are in minimal maintenance or abandoned.

## Alternatives
None named in the README.

## For you
Skip it unless you are building a Nextcloud application.
