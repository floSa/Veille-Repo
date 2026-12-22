# Humanizr/Humanizer

> **A .NET library that makes dates, numbers and durations readable**, according to the language.

## The problem
Formatting "2 minutes ago" or numbers spelled out in several languages is tedious.

## What it actually does
Extensions for strings, enums, dates, durations, numbers, quantities, collections and byte sizes.
Plurals and grammatical cases according to the culture.
A source generator produces the locale profiles.

## How it is wired
```mermaid
flowchart TD
  APP["Application"] --> DATE["DateHumanizeExtensions.cs"]
  APP --> NUM["NumberToWordsExtension.cs"]
  APP --> BYTE["ByteSizeExtensions.cs"]
  CFG["Configurator.cs"] --> LOC["LocaliserRegistry.cs"]
  GEN["HumanizerSourceGenerator.cs"] --> LOC
```

## Trying it
```bash
dotnet add package Humanizer
```

## Cost and gotchas
Free, MIT according to the README. Some of the features cited are v4 previews.
A locale without a verified case throws `NotSupportedException`.

## What it is not
It is not a translation engine.
It does not add prepositions around durations.

## Alternatives
No alternative named in the README.

## For you
Skip it: limited to .NET, of no use in a Python data stack.
