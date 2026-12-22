# CocoaPods/CocoaPods

> **Long-standing dependency manager** for Xcode projects, now in maintenance mode.

## The problem
Integrating and updating Cocoa libraries and their dependencies by hand is painful.

## What it actually does
Reads a `Podfile`, resolves dependencies recursively, downloads the sources.
Creates and maintains an Xcode workspace to build everything.
Handles git, svn, mercurial and bazaar sources and HTTP archives.

## How it is wired
```mermaid
flowchart TD
  BIN["bin/pod"] --> CMD["command.rb"]
  CFG["config.rb"] --> CMD
  CMD --> CORE["lib/cocoapods.rb"]
  OVR["core_overrides.rb"] --> CORE
  UNIT["spec/unit"] --> CORE
```

## Trying it
No command documented in the README; it points to the installation guide.

## Cost and gotchas
A Ruby tool, on macOS with Xcode. No more active development.

## What it is not
Not a forward-looking choice for a new project, according to its own warning.
Not a tool for other languages.

## Alternatives
None named in the README.

## For you
Skip it: in maintenance and reserved for Apple development.
