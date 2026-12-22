# instructure/canvas-ios

> **iOS applications** of the Canvas learning platform for students, teachers and parents.

## The problem
Institutions on Canvas need access to courses from an iPhone or an iPad.

## What it actually does
Several Swift applications share a `Core` base for networking and models, with interface libraries. MDM configurations are supported. Scripts generate icons and secrets.

## How it is wired
```mermaid
flowchart TD
  STU["Student/"] --> CORE["Core/Core/"]
  TEA["Teacher/"] --> CORE
  PAR["Parent/"] --> CORE
  CORE --> BL["packages/BusinessLogic/"]
  STU --> INST["packages/InstUI/"]
  BIT[".bitrise/"] --> TP["TestPlans/"]
```

## Trying it
```bash
git clone git@github.com:instructure/canvas-ios.git
make provision
make sync
yarn test --scheme Core
```

## Cost and gotchas
macOS with Xcode and Homebrew. A Canvas instance is needed. Distributing your own version requires paid PSPDFKit licenses.

## What it is not
Not the Canvas platform itself. No declared license, so no free reuse.

## Alternatives
None cited in the README.

## For you
Skip: an iOS application specific to one product, unrelated to data and without a license.
