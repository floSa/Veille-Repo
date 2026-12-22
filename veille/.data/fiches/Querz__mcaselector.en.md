# Querz/mcaselector

> **Desktop tool** to export or delete chunks of a Minecraft Java world.

## The problem
A Minecraft world accumulates useless areas or areas to regenerate, impossible to remove cleanly by hand.

## What it actually does
Selects chunks and regions of a save to export or delete them. Gradle compiles the Java application and installers are produced for Windows, Linux and macOS.

## How it is wired
```mermaid
flowchart TD
  GP["gradle.properties"] --> BG["build.gradle"]
  BG --> SM["src/main"]
  SM --> W["installer/windows"]
  SM --> L["installer/linux"]
  SM --> M["installer/macos"]
```

## Trying it
No command documented in the README: download an installer or the jar.

## Cost and gotchas
Free. The tool modifies and deletes data: back up the world first. Download only from the official repository.

## What it is not
Neither a mod nor a tool for Bedrock Edition. It is not a block editor.

## Alternatives
No alternative named in the README.

## For you
Skip: a game tool, with no data or AI application.
