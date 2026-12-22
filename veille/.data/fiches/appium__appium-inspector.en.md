# appium/appium-inspector

> **Graphical inspector** for applications tested with Appium, for test engineers.

## The problem
Finding the element selectors of a mobile app blindly slows down test writing.

## What it actually does
Displays the app's screenshot and source tree, lets you interact, search for elements and run driver commands. Available as a desktop app or as an Appium server plugin, with cloud provider integrations.

## How it is wired
```mermaid
flowchart TD
  A["app/common"] --> B["app/web polyfills.js"]
  C["app/electron"] --> D["electron-builder.json"]
  E["electron.vite.config.mjs"] --> A
  E --> C
  F["plugins/index.mjs"] --> A
  G["test/e2e"] --> C
```

## Trying it
No documented command: download the app from the releases or install the plugin according to its README.

## Cost and gotchas
You need a running Appium server. The old web version at `inspector.appiumpro.com` is no longer tied to the team.

## What it is not
Not a test framework nor a replacement for Appium: it is an inspection interface.

## Alternatives
None cited in the README.

## For you
Skip: reserved for mobile UI testing, rarely the job of a data profile.
