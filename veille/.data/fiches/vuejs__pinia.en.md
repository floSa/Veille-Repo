# vuejs/pinia

> Typed **state management** for Vue applications, official successor to Vuex.

## The problem
Sharing state between Vue components without a store quickly becomes confusing.
Vuex's dynamic modules are not typed.

## What it actually does
`createPinia` installs the root; each `defineStore` declares state, getters and actions.
Devtools integration, hot reloading and subscriptions.
Nuxt and testing packages complete the core.

## How it is wired
```mermaid
flowchart TD
  CP["createPinia.ts"] --> ST["store.ts"]
  ST --> SUB["subscriptions.ts"]
  ST --> DT["devtools"]
  NX["nuxt/src/module.ts"] --> CP
  TS["testing/src/testing.ts"] --> ST
```

## Trying it
```bash
npm install pinia @vue/devtools-api
```

## Cost and gotchas
Free, MIT. The current version targets Vue 3; the v2 branch serves Vue 2.

## What it is not
Not a request or server-cache library.
Of no interest outside the Vue ecosystem.

## Alternatives
Vuex: the old store, which Pinia replaces.

## For you
Worth watching: only worth knowing if you build a Vue interface around a model.
