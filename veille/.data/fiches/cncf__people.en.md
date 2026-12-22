# cncf/people

> **Data on the CNCF foundation's people and GitHub access rights.**

## The problem
Keeping the cncf.io directories and the organization's repository permissions up to date by hand is error-prone.

## What it actually does
`people.json` feeds the site's lists (ambassadors, teams, committees).
`config.yaml` defines repositories, teams and permissions, applied by Sheriff after merge.
Changes go through pull requests.

## How it is wired
```mermaid
flowchart TD
  P["people.json"] --> S["schema.json"]
  M["Makefile"] --> S
  M --> Y[".yamllint"]
  Y --> C["config.yaml"]
  P --> W["site cncf.io"]
  C --> SH["Sheriff apply"]
```

## Trying it
No documented command: edit `people.json` or `config.yaml`, then open a PR.

## Cost and gotchas
Free (MIT). `formation` is not recursive, and renaming some teams breaks external consumers.
Do not use `settings.yml` at the repository level: Sheriff overwrites it.

## What it is not
Not software: it is a data and configuration registry.
The entries contain personal data.

## Alternatives
- cncf/sheriff: the engine that applies permissions, worth a look if the mechanism is what interests you.

## For you
Skip it unless you contribute to CNCF; the declarative GitHub permissions model remains a useful idea for team MLOps.
