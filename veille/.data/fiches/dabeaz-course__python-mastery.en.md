# dabeaz-course/python-mastery

> **Advanced Python course through exercises, by David Beazley, for programmers who already have the basics.**

## The problem
Knowing how to write scripts is not enough to understand how libraries and frameworks work.

## What it actually does
Provides PDF slides, exercises, their solutions and data. The solutions lead to a `structly` package. Expect 30 to 50 hours.

## How it is wired
```mermaid
flowchart TD
  R["README.md"] --> EX["Exercises/ex1_1.md"]
  EX --> S["Solutions/3_8/stock.py"]
  S --> ST["Solutions/6_4/structure.py"]
  ST --> P["Solutions/9_4/structly"]
  S --> D["Data/portfolio.csv"]
```

## Trying it
No command documented: clone the repository and open `PythonMastery.pdf`.

## Cost and gotchas
Free, under CC BY-SA 4.0 with attribution. The course mainly targets Python 3.6; notebooks are discouraged.

## What it is not
Not a beginner course. It covers neither typing, nor async, nor pattern matching, nor third-party libraries.

## Alternatives
- Practical Python Programming: the cited introductory course, to take first if the basics are missing.

## For you
Take it to consolidate the object model and metaprogramming: solid and free, despite an old base.
