# jwasham/coding-interview-university

> **Multi-month study plan** to prepare for software engineering interviews at large companies.

## The problem
Without a computer science degree, you don't know what to revise in algorithms and data structures before a technical interview.

## What it actually does
A long, ordered README: complexity, data structures, sorting, graphs, dynamic programming, networking, then optional topics.
It points to videos, books and exercise sites, with checkboxes and implementations to write yourself.
Translations in `translations/`, PDF cheat sheets in `extras/`, link checking by GitHub Actions.

## How it is wired
```mermaid
flowchart TD
  readme["README.md"] --> translations["translations/"]
  readme --> sheets["extras/cheat sheets/"]
  readme --> external(("External resources"))
  checker["links_checker.yml"] --> readme
  translations --> howto["how-to.md"]
```

## Trying it
```bash
git clone https://github.com/<YOUR_GITHUB_USERNAME>/coding-interview-university.git
cd coding-interview-university
git remote add upstream https://github.com/jwasham/coding-interview-university.git
git remote set-url --push upstream DISABLE
```

## Cost and gotchas
Free in itself, but books and a LeetCode subscription are recommended. The author spent months on it at 8 to 12 hours a day and considers that was excessive.

## What it is not
No JavaScript, HTML/CSS or SQL, and nothing specific to data or ML. Content under CC-BY-SA: redistribution requires share-alike.

## Alternatives
No alternative repository named in the README (roadmap.sh is cited as a website).

## For you
Open it only if you are preparing for an algorithms interview; for a data and MLOps job, the programme leaves out SQL and machine learning.
