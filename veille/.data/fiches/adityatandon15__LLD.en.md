# adityatandon15/LLD

> **Code and notes** from a video course on software design, in C++ and Java.

## The problem
SOLID principles and patterns stay abstract without code to read alongside the videos.

## What it actually does
The repository organises by lesson examples of SOLID principles and patterns (strategy, factory, observer, state).
It also contains case studies such as Tomato, MusicPlayerSystem and Chess.
It goes with a free playlist from the Coder Army channel.

## How it is wired
```mermaid
flowchart TD
  solid["Lecture 05 et 06 SOLID"] --> strat["Lecture 08 Strategy"]
  strat --> fact["Lecture 09 AbstractFactory"]
  fact --> obs["Lecture 12 Observer"]
  strat --> tomato["Lecture 11 Tomato"]
  obs --> chess["Lecture 37 Chess"]
```

## Trying it
No documented command.

## Cost and gotchas
Free. Without a licence, reusing the code is not permitted by default.
The last push dates from July 2025.

## What it is not
It is not a library or a self-contained course: the explanations are in the videos.
Nothing is in Python.

## Alternatives
No alternative named in the README.

## For you
Skip unless you are revising patterns before an interview, since the content is in C++ and Java and depends on the videos.
