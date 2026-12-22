# MisterJimson/flutter_keyboard_visibility

> **Flutter package** that signals when the keyboard appears and lets you dismiss it on tap.

## The problem
A mobile interface must react when the keyboard opens, without native code specific to each platform.

## What it actually does
Offers a builder, a provider and a controller with a stream to know the keyboard's visibility.
`KeyboardDismissOnTap` closes the keyboard on an outside tap; a global setting simulates visibility in tests.
Android and iOS are native; web and desktop return false.

## How it is wired
```mermaid
flowchart TD
  FK["flutter_keyboard_visibility/lib"] --> PI["platform_interface/lib"]
  FK --> AN["android"]
  FK --> IO["ios"]
  WE["web/lib"] --> PI
  LI["linux/lib"] --> PI
  EX["example"] --> FK
```

## Trying it
No documented command: add the package then wrap the widget tree with `KeyboardVisibilityBuilder` or `KeyboardVisibilityProvider`.

## Cost and gotchas
Free, requires a Flutter project. On web and desktop, the value always stays false.

## What it is not
Not a manager of keyboard insets or height.
Not real desktop support despite the packages present.

## Alternatives
- None mentioned in the README.

## For you
Skip it: a Flutter mobile UI building block, outside your data and MLOps ground.
