# joy-of-react/project-wordle

> **Guided exercise** for rebuilding Wordle in React, aimed at students of the Joy of React course.

## The problem
Learning React without a concrete project leaves the concepts abstract.
This assignment applies them to a well-known game.

## What it actually does
Provides a Parcel skeleton and five exercises: input, list, grid, logic, end of game.
Ships a `checkGuess` function that classifies each letter.
Offers bonus goals: on-screen keyboard and restart button.

## How it is wired
```mermaid
flowchart TD
  IH["public/index.html"] --> IJ["src/index.js"]
  IJ --> AP["App.js"]
  AP --> GM["Game.js"]
  GM --> DT["src/data.js"]
  GM --> GH["src/game-helpers.js"]
```

## Trying it
No literal command in the README: run locally with Node and NPM, see its development instructions.

## Cost and gotchas
Node required. The solution videos and the course are on the author's platform.
Repository frozen since 2024.

## What it is not
Not a finished game: the student completes the code.
Not a model of a React application for production.

## Alternatives
None cited in the README.

## For you
Skip: a beginner front-end exercise, useful only if you want to learn React.
