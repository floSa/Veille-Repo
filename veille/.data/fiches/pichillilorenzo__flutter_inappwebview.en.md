# pichillilorenzo/flutter_inappwebview

> Flutter plugin that embeds rich web views on mobile, desktop and web.

## The problem
Displaying web content in a Flutter app with fine-grained control requires native code per platform.

## What it actually does
A single Dart API relies on a common interface and one implementation per platform: Android WebView, Apple WKWebView, Windows WebView2, DOM on the web. The repository also contains an example, code generators and a test server.

## How it is wired
```mermaid
flowchart TD
  E["example"] --> C["flutter_inappwebview"]
  C --> I["platform_interface"]
  I --> A["android"]
  I --> IOS["ios"]
  I --> W["windows"]
  G["generators"] -.-> C
```

## Trying it
No shell command: add `flutter_inappwebview` to `pubspec.yaml`.

## Cost and gotchas
Flutter 3.32 minimum. Linux requires compiling WPE WebKit, Windows the NuGet CLI.

## What it is not
It is not a full browser. Support varies by platform.

## Alternatives
None named in the README.

## For you
Skip it: a mobile app building block, outside the data and models chain.
