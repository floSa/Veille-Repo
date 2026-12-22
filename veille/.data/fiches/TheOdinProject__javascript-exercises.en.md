# TheOdinProject/javascript-exercises

> **JavaScript exercises** tested with Jest, for learners following The Odin Project curriculum.

## The problem
Learning a language without automatic checking leaves you unsure whether your solution is correct.

## What it actually does
Each exercise contains instructions in Markdown, a file to complete and Jest tests.
You write the code, run the test, then re-enable the `test.skip` ones one by one.
A solutions folder provides an example to consult afterwards. Plop generators create new exercises.

## How it is wired
```mermaid
flowchart TD
  P["plopFile.js"] --> W["generators/writeExercise.js"]
  P --> R["generators/writeReadme.js"]
  W --> JS["helloWorld.js"]
  R --> RD["README.md"]
  JS --> SP["helloWorld.spec.js"]
  SP --> SO["solution/helloWorld-solution.js"]
  PK["package.json jest"] --> SP
```

## Trying it
```bash
cd javascript-exercises
npm install
cd foundations/data_types_and_conditionals/01_helloWorld
npm test helloWorld.spec.js
```

## Cost and gotchas
Free, but Node and npm are required, preferably installed with NVM. You must fork before working.

## What it is not
Neither a standalone course, since the exercises follow the TOP curriculum, nor a repository for submitting your solutions: PRs of that kind are closed.

## Alternatives
No alternative repository named in the README.

## For you
Only useful for learning JavaScript basics, which does not directly serve a Python-centred data / AI profile.
