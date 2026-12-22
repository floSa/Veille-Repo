# theos/theos

> Makefile-based **build system** for iOS, macOS, Linux and Windows programs.

## The problem
Compiling and packaging iOS programs outside the official tools requires a complex toolchain.

## What it actually does
The project includes `common.mk` and a type (tweak, application); the chosen target compiles with the Logos preprocessor, then a deb package is built and installed remotely.

## How it is wired
```mermaid
flowchart TD
  C["makefiles/common.mk"] --> T["tweak.mk"]
  T --> M["master/rules.mk"]
  M --> I["instance/rules.mk"]
  I --> L["bin/logos.pl"]
  I --> D["package/deb.mk"]
  D --> R["install/deb_remote.mk"]
```

## Trying it
No command documented in the README.

## Cost and gotchas
Needs a compilation toolchain and an SDK depending on the target, not documented here. License to be checked.

## What it is not
Not a general-purpose replacement for Xcode. The provided README is limited to one sentence.

## Alternatives
No alternative named in the README.

## For you
Skip it: iOS development tooling, unrelated to data or AI.
