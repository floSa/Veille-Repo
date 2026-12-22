# sass/dart-sass

> **Reference implementation of Sass** in Dart, which compiles SCSS to CSS.

## The problem
Writing large CSS stylesheets without variables or functions gets repetitive.

## What it actually does
Compiles SCSS and the indented syntax to CSS, from the command line or through JavaScript and Dart APIs.
Installs via npm, Homebrew, Chocolatey, Scoop, a standalone archive or Docker.
Includes an embedded mode over stdin and a browser version.

## How it is wired
```mermaid
flowchart TD
  CLI["bin/sass.dart"] --> SRC["lib/src"]
  LIB["lib/sass.dart"] --> SRC
  SRC --> AC["async_compile.dart"]
  NPM["package/"] --> LIB
  API["pkg/sass_api"] --> SRC
  GR["tool/grind.dart"] --> NPM
```

## Trying it
```bash
npm install -g sass
brew install sass/sass/sass
sass --embedded --version
```

## Cost and gotchas
Free. The old JavaScript API is deprecated and disappears in 2.0.0. `sass --embedded` is not available via npm; Jest requires special configuration.

## What it is not
Not Ruby Sass: a few behaviours differ.
Not an official Google product.

## Alternatives
- sass/node-sass: the old implementation, whose legacy API is carried over.

## For you
Skip: a front-end styling tool, useful only if you maintain a web interface.
