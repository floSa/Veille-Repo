# dhairyagothi/100_days_100_web_project

> **Collection of more than two hundred mini web projects for beginner developers.**

## The problem
A beginner lacks small, complete examples to read and modify.
Isolated tutorials give no progression.

## What it actually does
Each project (games, tools, components, clones) lives in a folder under `public`.
An `index.html` portal lists them from `projects.json`, validated by a schema.
The whole thing is deployed on Vercel and open to contributions.

## How it is wired
```mermaid
flowchart TD
  PJ["projects.json"] --> IDX["index.html"]
  SCH["projects.schema.json"] --> PJ
  SCR["scripts"] --> PJ
  IDX --> PUB["public - mini projets"]
  IDX --> LRN["learning"]
  VER["vercel.json"] --> IDX
```

## Trying it
```bash
git clone https://github.com/dhairyagothi/100_days_100_web_project.git
cd 100_days_100_web_project
python -m http.server 8000
```

## Cost and gotchas
Free; some Node projects require their own README.
Quality varies by contributor, and the licence is not identified by GitHub.

## What it is not
Not a structured course nor a library of reliable components.
The projects labelled AI are web demonstrations.

## Alternatives
None named in the README.

## For you
Skip it: these are web learning exercises, with no contribution to data or MLOps.
