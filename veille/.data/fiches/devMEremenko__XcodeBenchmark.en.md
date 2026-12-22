# devMEremenko/XcodeBenchmark

> **Measuring Xcode build time on Mac**, to choose your development machine.

## The problem
Spec sheets say poorly which Mac compiles fastest at the best price.

## What it actually does
Compiles a large Swift project with its dependencies and times it.
The README publishes times submitted by contributors, sorted by Xcode version.
Scripts record the machine's characteristics.

## How it is wired
```mermaid
flowchart TD
  BS["benchmark.sh"] --> SI["system-info.sh"]
  BS --> XW["XcodeBenchmark.xcworkspace"]
  XW --> XP["XcodeBenchmark.xcodeproj"]
  XP --> SRC["Source/"]
  PF["Podfile"] --> PD["Pods/"]
  XW --> PD
```

## Trying it
No readable command: the installation section is cut off in the excerpt; the script is called `benchmark.sh`.

## Cost and gotchas
Mac and Xcode required. Results from different Xcode versions cannot be compared.

## What it is not
Not a test bench for machine learning or the GPU: only compilation.

## Alternatives
None named in the README.

## For you
Skip it for AI: only useful if you are choosing a Mac to develop in Swift.
