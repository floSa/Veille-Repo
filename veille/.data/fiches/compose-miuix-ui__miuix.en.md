# compose-miuix-ui/miuix

> Compose Multiplatform **UI components** inspired by MIUI, for Kotlin developers.

## The problem
Reproducing this visual style on several platforms means writing your own components.

## What it actually does
Separate modules for components, preferences, icons, blur, rounded corners and navigation.
Light and dark themes, with Monet dynamic colours through `ThemeController`.
A demo application and a documentation site come with the library.

## How it is wired
```mermaid
flowchart TD
  C["miuix-core"] --> U["miuix-ui"]
  S["miuix-squircle"] --> U
  U --> P["miuix-preference"]
  U --> N["miuix-nav"]
  B["miuix-blur"] --> G["miuix-glass"]
  U --> E["example/shared"]
```

## Trying it
Gradle dependency, no shell command:
```bash
# implementation("top.yukonga.miuix.kmp:miuix-ui:<version>")
```

## Cost and gotchas
Free; actual requirement: Kotlin and Gradle. APIs may change without notice.

## What it is not
Not a stable library or an official Xiaomi kit.

## Alternatives
No alternative repository named in the README.

## For you
Skip: Kotlin mobile interfaces, outside your data / AI field.
