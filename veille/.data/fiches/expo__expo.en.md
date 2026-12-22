# expo/expo

> **A platform for creating Android, iOS and web applications in React and JavaScript.**

## The problem
Developing separately for each platform multiplies code and native settings.
Accessing device features often requires Swift or Kotlin.

## What it actually does
You start from a template, define navigation with Expo Router and run the app in Expo Go.
The SDK and the Modules API give access to native features.
The repository also contains the command line and the documentation. EAS offers hosted build and delivery services.

## How it is wired
```mermaid
flowchart TD
  T["templates"] --> APP["Application universelle"]
  APP --> R["packages/expo-router"]
  APP --> SDK["Expo SDK (packages)"]
  SDK --> M["expo-modules-core"]
  GO["apps/expo-go"] --> APP
  DEV["Développeur"] --> EAS["EAS services"]
```

## Trying it
```bash
npx create-expo-app
```

## Cost and gotchas
The code is open source; EAS is a set of hosted services whose prices are not in the README.
Contributing to the iOS client requires Xcode and CocoaPods.

## What it is not
It is not a simple UI component: it is a whole mobile development chain.
Expo Go is for trying out, not for distributing a final application.

## Alternatives
None named in the README.

## For you
Skip: mobile development, useful only if an AI product needs its own phone app.
