# fossunited/fossunited

> **Code of the FOSS United website and community platform, built on Frappe.**

## The problem
Managing a community's local chapters and hackathons calls for a dedicated tool.
The README says no more than that.

## What it actually does
A Frappe application whose doctypes carry the business logic.
Modules cover local chapters and hackathons.
The site pages and a Vue dashboard consume them; a Bruno collection tests the API.

## How it is wired
```mermaid
flowchart TD
  H["fossunited/handlers.py"] --> DT["fossunited/fossunited"]
  DT --> CH["fossunited/chapters"]
  DT --> HA["fossunited/foss_hackathon"]
  DT --> WWW["fossunited/www"]
  DASH["dashboard/src"] --> DT
  BRU["bruno-collection/api"] --> DT
```

## Trying it
```bash
uv add pre-commit
pre-commit install
```
For the full installation the README points to the development guide, which it does not reproduce.

## Cost and gotchas
You have to set up a Frappe environment. The AGPL requires publishing the modifications of an exposed service.

## What it is not
It is not a generic community management product.
It is designed for FOSS United's needs.

## Alternatives
None cited in the README.

## For you
Skip: a platform specific to one association, with nothing for a data or AI profile.
