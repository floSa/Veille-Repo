# paper-design/shaders

> Dependency-free canvas shaders, in React or JavaScript, to dress up websites.

## The problem
Writing shaders for an animated background requires rare graphics skills. Going from a mockup to code wastes time.

## What it actually does
The library provides animated or static effects adjustable by parameters (colours, speed, distortion). A React package wraps the vanilla version. Effects can also be designed in the Paper tool and then exported as code. They serve as backgrounds or masked textures.

## How it is wired
```mermaid
flowchart TD
  B["build.js"] --> C["packages/shaders"]
  B --> R["packages/shaders-react"]
  C --> R
  R --> G["docs/registry"]
  G --> D["docs/src"]
  P["publish.js"] --> R
```

## Trying it
```bash
npm i @paper-design/shaders-react
npm i @paper-design/shaders
```

## Cost and gotchas
Free. Pin the version: breaking changes are announced during the 0.0.x series.

## What it is not
It is not a 3D engine or a local shader editor: visual design goes through Paper.

## Alternatives
None named in the README.

## For you
Skip: web decoration, relevant to neither serious dashboards nor model serving.
