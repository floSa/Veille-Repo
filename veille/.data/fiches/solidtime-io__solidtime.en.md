# solidtime-io/solidtime

> **Self-hostable time tracking for freelancers and agencies, with projects and billable rates.**

## The problem
Tracking time per client and billing at the right rate ends up in spreadsheets or a closed SaaS.
Activity data leaves your premises.

## What it actually does
Times your work, organises clients, projects, tasks and members, with roles and multiple organisations.
Billable rates per project, member or organisation.
Imports Toggl, Clockify and a CSV; Laravel and Vue application with API and admin panel.

## How it is wired
```mermaid
flowchart TD
  SPA["Vue 3 et Inertia"] --> API["routes/api.php"]
  API --> CTL["Controllers/Api/V1"]
  CTL --> SVC["Services et Actions"]
  IMP["ImportService.php"] --> SVC
  SVC --> MOD["app/Models"]
  MOD --> PG["PostgreSQL"]
```

## Trying it
No command documented in the README; it points to the self-hosting guides and an examples repo.

## Cost and gotchas
Self-hosting is yours to operate, otherwise a cloud offering.
AGPL-3.0: modifying and exposing the service requires publishing the changes.

## What it is not
Not an invoicing or full project management tool.
AI-written tickets and discussions are rejected by the maintainers.

## Alternatives
None cited in the README as an alternative; Toggl and Clockify are only import sources.

## For you
Watch if you bill data consulting: self-hosting keeps your time records at home.
