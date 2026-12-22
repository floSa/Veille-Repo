# hui-z/image_gallery_saver

> **Flutter plugin that saves images and files to the Android or iOS gallery.**

## The problem
The `image_picker` plugin lets you choose an image from the gallery but not save one to it.

## What it actually does
The Dart API sends bytes or a file path to native code, Kotlin on Android and Swift on iOS, which writes to the gallery. Handles images, videos and gifs, with quality and name as options.

## How it is wired
```mermaid
flowchart TD
  EX["example/lib/main.dart"] --> API["image_gallery_saver.dart"]
  API --> KT["ImageGallerySaverPlugin.kt"]
  API --> SW["SwiftImageGallerySaverPlugin.swift"]
  MAN["AndroidManifest.xml"] --> KT
  POD["image_gallery_saver.podspec"] --> SW
```

## Trying it
No command documented: you add `image_gallery_saver` to the dependencies in `pubspec.yaml`.

## Cost and gotchas
Permissions to declare: photo usage description on iOS, storage on Android. No push since August 2024, 207 open issues.

## What it is not
It is neither an image picker nor a permission manager. Support for recent system versions is not documented.

## Alternatives
None named for the same use in the README.

## For you
Skip, because it is a poorly maintained mobile utility, useless outside a Flutter application.
