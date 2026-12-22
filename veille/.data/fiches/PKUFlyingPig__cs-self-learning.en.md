# PKUFlyingPig/cs-self-learning

> **Self-study guide** in computer science, gathering open university courses, in Chinese and English.

## The problem
Good open courses are plentiful but poorly ordered, with assignments of unknown difficulty.

## What it actually does
An online book with a 2 to 3 year roadmap and course sheets per discipline.
It covers mathematics, algorithms, systems, databases, AI, deep learning and security.
Pages accept comments; an English version exists.

## How it is wired
```mermaid
flowchart TD
  learner(("Autodidacte")) --> index["docs/index.md"]
  index --> plan["CS学习规划.md"]
  plan --> math["数学基础"]
  plan --> systems["操作系统"]
  plan --> ai["人工智能"]
  plan --> dl["深度学习"]
  ai --> courses(("Cours externes"))
```

## Trying it
No documented command: read online.

## Cost and gotchas
Free. The written part is under MIT, the cited courses and books keep their own licences.

## What it is not
Not a course in itself: it points to external resources. The README is in Chinese and the path reflects one student's experience.

## Alternatives
No alternative repository named in the README.

## For you
Look at the deep learning and systems pages to pick a course with real assignments, via the English version.
