# react/react-native

> **Framework for native applications** on Android and iOS written in React and JavaScript.

## The problem
Developing separately for iOS and Android doubles the work and requires two native skill sets.

## What it actually does
React components are rendered by each platform's native views.
Native modules expose platform code to JavaScript, and Fast Refresh applies changes without recompiling.
The README recommends going through a framework, Expo first.

## How it is wired
```mermaid
flowchart TD
  app["React app"] --> api["React Native APIs"]
  api --> ui["BridgelessUIManager.js"]
  ui --> fabric["UIManagerBinding.cpp"]
  fabric --> views["RCTViewManager.h"]
  views --> platform["Platform UI"]
  server["runDevServer.js"] --> app
```

## Trying it
```bash
npx create-expo-app@latest
```

## Cost and gotchas
Free under MIT. Native builds assume the Android and iOS tools, which the README does not detail.

## What it is not
Not a website wrapped in a window: rendering is native. Nor is it a solution for Python applications.

## Alternatives
No alternative repo named in the README.

## For you
Relevant only if you have to ship a mobile app around a model and already know React; otherwise outside your field.
