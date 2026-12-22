# FreeCodeCampChina/freecodecamp.cn

> **Code and curriculum** of the Chinese version of freeCodeCamp, for learning the web.

## The problem
Learning web development without a guided path or concrete projects is discouraging.

## What it actually does
A JavaScript curriculum in the browser, with four certifications: front end, visualisation, back end and full stack.
The last one rests on projects for non-profits.
The code adds job listings and social login.

## How it is wired
```mermaid
flowchart TD
  C["client/index.js"] --> A["App.jsx"]
  S["server.js"] --> R["a-services.js"]
  R --> J["job.js"]
  R --> H["hikes.js"]
  SD["seed/index.js"] --> CH["challenge.js"]
  S --> AU["passport-providers.js"]
```

## Trying it
No command documented in the README: the site runs at freeCodeCamp.cn.

## Cost and gotchas
Free, with an account. The repository has not been pushed to since July 2023, and the stack (jQuery, Bootstrap) has aged.

## What it is not
Not the current international freeCodeCamp. No local installation is explained.

## Alternatives
None named in the README.

## For you
Skip: a dated web curriculum aimed at a Chinese-speaking audience.
