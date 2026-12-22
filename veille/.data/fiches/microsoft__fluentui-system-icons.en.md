# microsoft/fluentui-system-icons

> **Microsoft icon collection** for Android, iOS, macOS, Flutter and the web.

## The problem
Bringing together consistent icons, in several sizes and reading directions, on each platform.

## What it actually does
Provides icons in regular and filled versions, as SVG and native libraries.
Metadata indicates the right-to-left behaviour.
The scripts in `importer/` generate libraries and fonts.

## How it is wired
```mermaid
flowchart TD
  gen["importer/generate.js"] --> and["android/library"]
  gen --> ios["ios/"]
  font["importer/generateFont.js"] --> fonts["fonts/"]
  font --> flu["flutter/lib"]
  gen --> react["packages/react-icons"]
  and --> demo["android/sample-showcase"]
```

## Trying it
```bash
corepack enable
yarn install
yarn nx run system-icons-processing:check:assets-metadata
```

## Cost and gotchas
Free, MIT. For simple use, the SVGs can be copied directly; installation goes through Maven, CocoaPods or pub.

## What it is not
Not a UI component library.
The commands above are for contributors, not users.

## Alternatives
None mentioned in the README.

## For you
Ignore: a design resource, at most a few SVGs for a diagram or an application.
