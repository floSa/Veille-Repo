# fineanmol/Hacktoberfest2024

> **Static practice site** where beginners add their name through a pull request.

## The problem
A beginner does not know how to make a first pull request.
They need a no-stakes repository to practise on.

## What it actually does
An `index.html` page displays the contributors listed in `contributors/contributorsList.js`.
You fork, add your name, open a pull request.
The README points to a new Hacktoberfest 2026 repository, this one being swamped with conflicts.

## How it is wired
```mermaid
flowchart TD
  I["index.html"] --> C["site-config.js"]
  C --> M["site-meta.json"]
  P["page-ui.js"] --> U["contributors-ui.js"]
  U --> L["contributorsList.js"]
  I --> R["render-docs.js"]
```

## Trying it
```bash
git clone https://github.com/fineanmol/Hacktoberfest2026.git
cd Hacktoberfest2026
git checkout -b my-new-branch
git push origin my-new-branch
```

## Cost and gotchas
A GitHub account is enough.
Pull requests may not be merged because of the announced conflicts.

## What it is not
It is not a software project useful beyond the exercise.
The commands in the README target the 2026 repository, not this one.

## Alternatives
- fineanmol/Annoying-submit-button: another Hacktoberfest exercise by the same author.

## For you
Ignore it: a first-step Git exercise, nothing for someone who already masters pull requests.
