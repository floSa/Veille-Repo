# thebookisclosed/ViVe

> **C# library and tool to enable Windows feature experiments.**

## The problem
Windows turns on some new features through A/B testing: you cannot choose to see them with ordinary settings.

## What it actually does
The `FeatureManager` class reads and modifies these features through NTDLL exports, with persistence across boots. ViVeTool is the command line for advanced users and translates identifiers with a dictionary.

## How it is wired
```mermaid
flowchart TD
  prog["ViVeTool/Program.cs"] --> args["ArgumentBlock.cs"]
  prog --> fm["FeatureManager.cs"]
  prog --> names["FeatureNaming.cs"]
  names --> dict["FeatureDictionary.pfs"]
  fm --> nt["NativeMethods.Ntdll.cs"]
  nt --> types["NativeStructs.cs"]
```

## Trying it
No command documented.

## Cost and gotchas
Windows 10 build 18963 minimum. Modifying unreleased features can destabilize the system. GPL-3.0, last push in March 2025.

## What it is not
Not an official tool nor a setting supported by Microsoft.

## Alternatives
No alternative named in the README.

## For you
Skip it: Windows tinkering of no use for data or MLOps.
