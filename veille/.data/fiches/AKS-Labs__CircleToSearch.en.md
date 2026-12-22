# AKS-Labs/CircleToSearch

> **An Android app to circle an area of the screen and search it or extract its text.**

## The problem
Google's equivalent feature is restricted to certain devices and to its own engine only.

## What it actually does
Image search to Google Lens, Bing, Yandex, TinEye, ChatGPT or Perplexity.
Offline OCR with Tesseract, importable models, and code reading.
Triggered by the status bar, a bubble or as the default assistant.

## How it is wired
```mermaid
flowchart TD
  set["settings.gradle.kts"] --> abld["app/build.gradle.kts"]
  abld --> asrc["app/src"]
  asrc --> osrc["OCR-translation/src"]
  bind["bindings-bindgen"] --> osrc
  ver["libs.versions.toml"] --> abld
```

## Trying it
No command documented: install from F-Droid or Google Play.

## Cost and gotchas
Free, Android 10 minimum. Image search sends the selected area to the chosen engine; only OCR and QR stay local.

## What it is not
It is not a fully offline search or a local vision model.

## Alternatives
No alternative repository named in the README.

## For you
Skip it, as it is a phone utility, with no use in a data pipeline.
