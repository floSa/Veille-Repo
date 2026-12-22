# Kyosee/VeneraX

> **Extensible cross-platform comic reader, a fork of Venera.**

## The problem
Reading and synchronising local and online comics across several devices often takes several applications.

## What it actually does
Reads sources through JavaScript extension scripts, and local PDFs.
Synchronises over WebDAV, tracks updates and downloads in the background.
Experimental AI translation: local OCR, then the text is sent to an LLM configured by the user.

## How it is wired
```mermaid
flowchart TD
  main["lib/main.dart"] --> pages["lib/pages"]
  pages --> comps["lib/components"]
  pages --> found["lib/foundation"]
  found --> net["lib/network"]
  ocr["native/ocr - Rust"] --> found
  pkgs["packages/webdav_client"] --> found
```

## Trying it
```bash
flutter pub get
flutter build apk
flutter build linux
```

## Cost and gotchas
Free. Translation may cost LLM calls. Android requires your own signing key to build. Development is announced as AI-driven.

## What it is not
It is not a content library: no source is provided. The legality of added extensions rests with the user.

## Alternatives
- venera-app/venera: the original project.

## For you
Skip, since this is a leisure reader; only the OCR-then-LLM pipeline may be of interest out of curiosity.
