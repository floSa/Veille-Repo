# venera-app/venera-prime

> Flutter **comic reader**, an unofficial fork of Venera, with sources written in JavaScript.

## The problem
Reading a collection that is local, on a NAS or remote requires a reader that can plug in varied sources.

## What it actually does
Reads local or network comics, manages favourites and downloads.
The sources are JavaScript scripts; comments, tags and login are available if the source allows it. A headless mode is documented.

## How it is wired
```mermaid
flowchart TD
  main["lib/main.dart"] --> pages["lib/pages"]
  pages --> comp["lib/components"]
  pages --> found["lib/foundation"]
  found --> net["lib/network"]
  net --> rhttp["packages/rhttp"]
  utils["lib/utils"] --> saf["packages/flutter_saf"]
```

## Trying it
```bash
flutter build apk
```

## Cost and gotchas
Free, but must be compiled with Flutter and Rust. Third-party sources run JavaScript: only add ones you have reviewed.

## What it is not
Not the official Venera project: it is a fork maintained by a third party.
Not a content catalogue; the README asks for lawful use.

## Alternatives
- Venera: the original project this repository is a fork of.

## For you
Skip: a leisure reader unrelated to data or AI.
