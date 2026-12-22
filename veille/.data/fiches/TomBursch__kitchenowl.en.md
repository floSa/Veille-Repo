# TomBursch/kitchenowl

> Self-hosted manager for groceries, recipes, meal plans and expenses, for households.

## The problem
Grocery lists on paper or in messaging apps get out of sync. Household recipes and expenses end up scattered.

## What it actually does
A Flutter application, mobile, web and desktop, syncs the list between users in real time, with partial offline support. It handles recipes, meal planning and household balances. A Flask API with alembic migrations holds the data.

## How it is wired
```mermaid
flowchart TD
  M["kitchenowl/android et ios"] --> L["kitchenowl/lib"]
  L --> A["backend/app"]
  A --> MIG["backend/migrations"]
  DF["Dockerfile"] --> DC["docker-compose.yml"]
  DC --> A
```

## Trying it
No command in the README, which points to the getting-started guide.

## Cost and gotchas
Free, but you host it yourself with Docker. The project declares itself in public alpha.

## What it is not
It is not a turnkey hosted service. Breakage is still possible according to the author.

## Alternatives
None named in the README.

## For you
Skip: a home tool; only worth a look if you are after a Flask and Flutter example.
