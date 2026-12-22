# osfans/trime

> **Android keyboard** based on the Rime engine, for typing Chinese and its dialects.

## The problem
Common keyboards poorly cover dialects and shape-based input methods.

## What it actually does
Android front-end for librime via JNI, with configurable phonetic and shape-based methods. Kotlin and Java code, Rime data, code generation and a dependency patch.

## How it is wired
```mermaid
flowchart TD
  MK["Makefile"] --> BL["build-logic"]
  BL --> GV["libs.versions.toml"]
  GV --> SRC["app/src"]
  CG["codegen"] --> SRC
  DAT["app/data"] --> SRC
  PA["patches/lua.patch"] --> SRC
```

## Trying it
```bash
git clone git@github.com:osfans/trime.git
git submodule update --init --recursive
make debug
```

## Cost and gotchas
Building requires the Android SDK and NDK, JDK 17 and Python 3. Input configurations are added separately.

## What it is not
Not a general-purpose keyboard geared to French or English.

## Alternatives
No alternative named in the README.

## For you
Skip: Chinese input on mobile, unrelated to data or AI.
