# DFE-Digital/apply-for-teacher-training

> **British public service** for applying to teacher training courses, in Rails.

## The problem
Candidates, training providers and support need to handle applications in one place.

## What it actually does
Candidate, provider, support and referee interfaces, plus APIs.
Synchronised with the Find service for courses. Deployed on Azure Kubernetes via Terraform.

## How it is wired
```mermaid
flowchart TD
  R["config/routes"] --> C["app/controllers"]
  C --> F["app/forms"]
  C --> S["app/services"]
  F --> S
  S --> D["db/schema.rb"]
  T["terraform/aks"] --> C
```

## Trying it
```bash
bundle exec rake erd
```
Installation is described in the development guides, not reproduced in the README.

## Cost and gotchas
Ruby 4.0.9, Node 24 and PostgreSQL 17; the Azure infrastructure is specific to the department.

## What it is not
Not generic application software to reinstall elsewhere.

## Alternatives
Not documented.

## For you
Skip as a tool: at most an example of a Rails public service documented with ADRs.
