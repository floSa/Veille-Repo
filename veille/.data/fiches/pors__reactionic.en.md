# pors/reactionic

> **Ionic components** ported to React for building hybrid mobile apps in JavaScript.

## The problem
Ionic v1 relied on Angular. React developers could not use its components directly.

## What it actually does
Provides React components mirroring Ionic's: navigation, lists, modals, tabs, side menus.
Relies on Ionic's SCSS stylesheets and icons.
A "kitchen sink" demo serves as a starting point. Ionic v2 support was announced without a date.

## How it is wired
```mermaid
flowchart TD
  IDX["src/index.js"] --> NAV["ionNavView.js"]
  IDX --> LST["ionList.js"]
  IDX --> MOD["ionModal.js"]
  MOD --> ANI["animate.js"]
  NAV --> CON["containers.js"]
  LST --> KEY["keyboard.js"]
  SC["_ionic.scss"] --> RS["_reactionic.scss"]
```

## Trying it
```bash
npm install reactionic --save
```

## Cost and gotchas
Free. Last push in 2019 and license not identified by GitHub. The dependencies are probably outdated compared with current React versions.

## What it is not
Not React Native: it is web hybrid. Not compatible with Ionic v2 or later. Does not depend on Meteor, although inspired by Meteoric.

## Alternatives
No repository clearly named in the README, apart from Meteoric cited as a model.

## For you
Skip it: a project stalled for years and tied to an obsolete Ionic version.
