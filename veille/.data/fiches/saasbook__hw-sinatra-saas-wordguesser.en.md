# saasbook/hw-sinatra-saas-wordguesser

> **Guided assignment** for learning to build a SaaS application with Sinatra, aimed at ESaaS students.

## The problem
Moving from a local program to a web service means managing state, routes and deployment.
These concepts are hard to learn without a guided exercise.

## What it actually does
Provides a word-guessing game to complete in Ruby, with RSpec tests already written.
You then expose it with Sinatra and validate it with the supplied Cucumber scenarios.
The game is finally deployed on Render.

## How it is wired
```mermaid
flowchart TD
  RU["config.ru"] --> APP["app.rb routes"]
  APP --> GAME["lib/wordguesser_game.rb"]
  APP --> VW["views"]
  SPEC["spec/wordguesser_game_spec.rb"] --> GAME
  FEAT["features/guess.feature"] --> STEP["game_steps.rb"]
  STEP --> APP
```

## Trying it
No command documented in the README: it asks you to fork the repository and then clone your fork.

## Cost and gotchas
Ruby is required, as well as a GitHub account and Render hosting. The text dates from 2015, with touch-ups until 2017.

## What it is not
It is not a finished application: the code is there to be completed.
It is not a Rails course.

## Alternatives
No alternative named in the README.

## For you
Skip: an introductory web exercise in Ruby, far from a data or MLOps profile.
