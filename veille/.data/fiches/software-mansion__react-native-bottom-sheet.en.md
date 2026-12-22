# software-mansion/react-native-bottom-sheet

> **Bottom sheet components for React Native applications.**

## The problem
A smooth sliding panel, with gestures and snap points, is tricky to write for iOS, Android and web.

## What it actually does
Provides `BottomSheet` and `ModalBottomSheet`.
Native rendering goes through a Fabric component with a C++ node shared between iOS and Android.
A web variant reimplements gestures and snap points in TypeScript.

## How it is wired
```mermaid
flowchart TD
  BS["BottomSheet.tsx"] --> NC["BottomSheetNativeComponent.ts"]
  MBS["ModalBottomSheet.tsx"] --> NC
  NC --> CPP["BottomSheetViewShadowNode.cpp"]
  CPP --> IOS["ios/HostingView"]
  CPP --> AND["android host"]
  BS --> WEB["src/web"]
```

## Trying it
No command documented in the README; it points to the documentation.

## Cost and gotchas
Free, under the MIT licence.
The README gives neither required versions nor installation.

## What it is not
Not a complete interface kit.
Of no interest outside a React Native application.

## Alternatives
None named in the README.

## For you
Skip: a mobile component, unrelated to data or AI.
