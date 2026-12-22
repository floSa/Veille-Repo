# twostraws/HackingWithSwift

> **Source code** of the free Hacking with Swift course for learning iOS development.

## The problem
Following a tutorial without the complete code leaves you stuck at the first error.

## What it actually does
Organises the projects into numbered folders, in two tracks: classic (UIKit and SpriteKit) and SwiftUI. Starter projects are provided where useful. The README adds links to what is new in each version of Swift and iOS.

## How it is wired
Simplified diagram based on the one provided.
```mermaid
flowchart TD
  R["README.md"] --> C2["Classic/project2"]
  R --> S2["SwiftUI/project2"]
  C2 --> C6["Classic/project6a"]
  C6 --> C23["Classic/project23"]
  S2 --> S8["SwiftUI/project8"]
  S8 --> S15["SwiftUI/project15"]
```

## Trying it
No documented command: open a project in Xcode.

## Cost and gotchas
Free; the related books are paid. You need a Mac with Xcode. The SwiftUI projects target Xcode 15 and iOS 17, so they lag behind recent versions.

## What it is not
It is not the course itself: the explanations are on the website. Neither a library nor an application template.

## Alternatives
None named in the README.

## For you
Outside your data and AI field, unless you want to learn iOS.
