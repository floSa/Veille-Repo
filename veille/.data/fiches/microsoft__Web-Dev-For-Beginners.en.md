# microsoft/Web-Dev-For-Beginners

> **12-week course** on web basics, through projects, for beginners and teachers.

## The problem
A web beginner does not know where to start or how to check they have understood.

## What it actually does
24 lessons in HTML, CSS and JavaScript with projects: terrarium, typing game, browser extension, space game, banking app.
Each lesson has pre- and post-quizzes, an assignment and a challenge.
An AI assistant project and many translations round it off.

## How it is wired
```mermaid
flowchart TD
  start["1-getting-started-lessons"] --> js["2-js-basics"]
  js --> terra["3-terrarium"]
  terra --> game["6-space-game"]
  game --> bank["7-bank-project"]
  bank --> ai["10-ai-framework-project"]
  quiz["quiz-app"] --> js
```

## Trying it
```bash
git clone https://github.com/microsoft/Web-Dev-For-Beginners.git
```

## Cost and gotchas
Free under MIT. Codespaces and the Azure services mentioned may have their own quotas or costs.

## What it is not
Deliberately without a JavaScript framework. It is not a data or AI course, despite the pointers to other Microsoft curricula.

## Alternatives
No alternative repository named in the README.

## For you
Web beginner level, far from data and MLOps work: something to pass on to someone starting out, not to follow.
