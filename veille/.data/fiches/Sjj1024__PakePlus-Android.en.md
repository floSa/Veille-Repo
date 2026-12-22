# Sjj1024/PakePlus-Android

> **Website wrapper** into a lightweight application, compiled in the cloud by GitHub Actions.

## The problem
Turning a site or a web build into an application forces you to install heavy compilation toolchains.

## What it actually does
Wraps a URL or static files into an application, with JavaScript injection.
The tool forks a template repo to your account and compiles via GitHub Actions.
The README mostly describes PakePlus (Tauri, desktop); the role of the Android folders remains unclear.

## How it is wired
```mermaid
flowchart TD
  CFG["scripts/ppconfig.json"] --> WK["ppworker.cjs"]
  WK --> GR["app/build.gradle.kts"]
  WWW["scripts/www"] --> SRC["app/src webview"]
  GR --> SRC
  LIB["libs.versions.toml"] --> GR
```

## Trying it
```bash
pnpm i
pnpm run dev
pnpm run build
```

## Cost and gotchas
You need a GitHub token with broad permissions (administration, contents, actions).
On macOS the application is not signed and requires removing the quarantine by hand.

## What it is not
Not native development: it is a page in a webview.
Hiding a site's address is not security.

## Alternatives
Tauri 2, mentioned as an approach with a heavier environment.

## For you
Skip, since wrapping a demo does not justify handing over such a permissive token.
