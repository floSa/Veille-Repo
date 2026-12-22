# cncf/toc

> Governance **repository** of the CNCF technical committee, for cloud native projects.

## The problem
Without public rules, nobody knows how a project enters the CNCF, matures or gets archived.

## What it actually does
Documents the committee members, the principles, the graduation criteria and the project review files. The READMEs of the technical groups are generated from `tags.yaml` and templates.

## How it is wired
```mermaid
flowchart TD
  P["PRINCIPLES.md"] --> G["process/graduation_criteria.md"]
  G --> O["operations/project-reviews"]
  O --> PR["projects/"]
  TP["generator/tag_readme.tmpl"] --> GN["generator/readme_app.go"]
  GN --> TG["tags/"]
```

## Trying it
No command documented: everything is read on GitHub.

## Cost and gotchas
Free. Group READMEs are not edited by hand but through `tags.yaml`.

## What it is not
Neither software nor the listing of CNCF project code. Licence not declared, so reuse of the texts is uncertain.

## Alternatives
not documented

## For you
Watch if you choose MLOps building blocks on Kubernetes: the maturity criteria help judge a project before adopting it.
