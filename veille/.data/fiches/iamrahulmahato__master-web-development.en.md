# iamrahulmahato/master-web-development

> **Collection of mini HTML, CSS and JavaScript projects for learning web development.**

## The problem
A beginner lacks concrete examples to read and redo.
Theory alone does not teach the browser APIs.

## What it actually does
A showcase site at the root links to standalone mini projects, mostly games and utilities.
The stated goal is to master HTML, CSS, JavaScript and APIs such as localStorage and IndexedDB.
A few projects add a small Flask backend.

## How it is wired
```mermaid
flowchart TD
  IDX["index.html"] --> CSS["navbar.css et footer.css"]
  IDX --> JS["script.js et popup.js"]
  IDX --> PRO["projects"]
  IDX --> CH["challenges"]
  PRO --> SOL["Solitare_Game"]
  PRO --> ATS["ATS-SCORE-RECOZNIZER/app.py"]
```

## Trying it
No command documented in the readable part of the README; the projects can be viewed online.

## Cost and gotchas
Free. Several links in the README point to `yourwebsite.com` or to the wrong project.

## What it is not
It is neither a structured course nor reference code.
Quality from one project to the next is not guaranteed, and there are many open issues.

## Alternatives
None cited in the README.

## For you
Skip: it is front-end beginner material, with nothing for a data or MLOps profile.
