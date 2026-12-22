# ionic-team/capacitor

> **Native bridge** to run a web application on iOS, Android and the web.

## The problem
Publishing a web application in the stores otherwise requires writing a native application.

## What it actually does
Runs the web in a WebView and relays calls to Swift, Kotlin or Java plugins.
The CLI creates native projects from templates and syncs the web build into them.
Compatible with most Cordova plugins.

## How it is wired
```mermaid
flowchart TD
  CR["core/src/runtime.ts"] --> NB["core/native-bridge.ts"]
  NB --> CB["CapacitorBridge.swift"]
  NB --> BR["Bridge.java"]
  CLI["cli/src/tasks/sync.ts"] --> TPL["gabarits natifs"]
  BR --> PL["Plugin.java"]
```

## Trying it
```bash
npm install @capacitor/core @capacitor/cli
npx cap init
npm install @capacitor/android
npx cap add android
```

## Cost and gotchas
Free, MIT. You need the Android tools or Xcode, and store accounts to publish.

## What it is not
Not an interface framework: without Ionic, the native UI is still yours to build.
No native rendering of components.

## Alternatives
- Cordova: similar in spirit, if the project already depends on it.

## For you
Skip, unless you need a mobile demo of a model, since mobile development is not your line of work.
