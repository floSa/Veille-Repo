# GSA-TTS/identity-idp

> Code of the Login.gov identity provider, a single account to access US government services.

## The problem
Each federal agency managed its own accounts; Login.gov offers a single account and password.

## What it actually does
Repository of the secure.login.gov IdP. The README says almost nothing about it: links to local setup, A/B tests, back-end and front-end architecture, and security. The details of how it works are not documented here.

## How it is wired
Simplified diagram based on the sheet, no diagram provided.

```mermaid
flowchart LR
    U["Utilisateur"] --> I["Login.gov IdP"]
    I --> A["Agences partenaires"]
```

## Trying it
No command documented in the README. It points to the "Local Development" documentation and says to use `make README.md` to regenerate it.

## Cost and gotchas
Real deployment is complex: the README does not explain it. The license is present but not identified.

## What it is not
Not a reusable authentication library: it is the code of a specific State service.

## Alternatives
No alternative named in the README.

## For you
Ignore: code of a government service, to be read only to study an identity architecture at large scale.
