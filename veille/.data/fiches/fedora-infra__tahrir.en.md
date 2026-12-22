# fedora-infra/tahrir

> **Flask application** of the Fedora project to issue Open Badges digital badges.

## The problem
Recognizing a community's contributions requires an issuer of verifiable badges.

## What it actually does
Flask views and API that read and write the database and send notifications.
React front end with OIDC authentication.
Ansible deploys the development environment.

## How it is wired
```mermaid
flowchart TD
F["frontend React"] --> EP["tahrir/endpoints"]
APP["tahrir/app.py"] --> V["tahrir/views"]
APP --> EP
EP --> DB["database.py"]
EP --> N["notifications.py"]
AN["devel/ansible"] --> APP
```

## Trying it
No command documented in the README, which refers to the documentation.

## Cost and gotchas
An OIDC provider and a database to plan for.
License not identified by GitHub.

## What it is not
Not a generic turnkey service: it is tailored for Fedora.
Very brief README.

## Alternatives
None named in the README.

## For you
Skip it, unless you need to gamify a community, outside the data and MLOps field.
