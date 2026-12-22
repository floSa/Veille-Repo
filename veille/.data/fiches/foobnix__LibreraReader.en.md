# foobnix/LibreraReader

> Android **e-book reader** for many formats, including PDF, EPUB, DjVu and CBZ.

## The problem
Mobile readers are often limited to a few book formats.

## What it actually does
Opens PDF, EPUB, MOBI, DjVu, FB2, DOCX, CBZ and others, as well as OPDS catalogs.
Rendering goes through a native engine based on MuPDF.
Available in free, PRO and F-Droid versions.
The F-Droid variant builds without Google services.

## How it is wired
```mermaid
flowchart TD
  GR["build.gradle.kts"] --> APP["app/src"]
  GR --> PRO["libPro"]
  APP --> DEP["libDepFree"]
  APP --> JNI["Builder/jni"]
  JNI --> SRC["Builder/src"]
  FL["fastlane/metadata"] --> APP
```

## Trying it
```bash
cd Builder
./link_to_mupdf_x.x.x.sh
cd ..
./gradlew assembleFdroid
```

## Cost and gotchas
Paid PRO version. Building requires NDK 20 or later and a keystore, plus Firebase outside F-Droid. The README announces that development is frozen because of the war in Ukraine, despite recent releases.

## What it is not
It is neither a library nor a reusable text extraction tool. AGPL components are included.

## Alternatives
No external alternative named in the README.

## For you
Skip it: a consumer reading app, of no interest for a document pipeline.
