# mulesoft/data-weave-cli

> **Command-line tool** that transforms JSON, XML, CSV and YAML with the DataWeave language.

## The problem
Converting and filtering data between formats forces you to write throwaway scripts.

## What it actually does
`dw run` applies a script to a file or standard input and chooses the output format.
"Spells" and a Maven dependency manager add libraries.
The engine is compiled natively with GraalVM and exposed to Node and Python.

## How it is wired
```mermaid
flowchart TD
  DW["DWCLI.java"] --> PR["PicoRunScript.java"]
  PR --> NR["NativeRuntime.scala"]
  NR --> DM["MavenDependencyManager.scala"]
  NL["NativeLib.java"] --> SR["ScriptRuntime.java"]
  PY["runtime.py"] --> NL
  NJ["dataweave.ts"] --> NL
```

## Trying it
```bash
brew tap mulesoft-labs/data-weave
brew install dw
dw help
```

## Cost and gotchas
Free, BSD-3. Compilation requires GraalVM and Java 21+. The language itself is announced as being opened up, not yet published.

## What it is not
It is not the MuleSoft platform.
It is not a distributed processing engine.

## Alternatives
No alternative named in the README.

## For you
Keep an eye on it if you juggle XML and JSON in the shell; otherwise Python stays simpler than a proprietary language to learn.
