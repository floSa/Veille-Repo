# operately/operately

> Self-hostable company **management platform** linking goals, projects and teams.

## The problem
Generic tools leave each team to invent its own goal tracking and progress check-ins.

## What it actually does
Tracks goals and OKRs linked to projects, tasks, milestones and regular check-ins.
Offers team spaces, forums, documents and permission management.
A CLI, an API and agent skills let you create goals and reports.

## How it is wired
```mermaid
flowchart TD
  F1["turboui/src"] --> B1["app/lib Elixir"]
  C1["cli/src"] --> B1
  C2["desktop/src-tauri"] --> F1
  B2["app/priv"] --> B1
  O1["Dockerfile.prod"] --> B1
  O2["docker-compose.yml"] --> O1
```

## Trying it
```bash
wget -q https://github.com/operately/operately/releases/latest/download/operately-single-host.tar.gz
tar -xf operately-single-host.tar.gz
cd operately
./install.sh
docker compose up --wait --detach
```

## Cost and gotchas
Self-hosting with Docker, or a flat-rate SaaS offering. The README announces Apache 2.0 but GitHub does not identify it, and an `app/ee` folder exists.

## What it is not
Not a free-form space like Notion: processes are imposed. Aimed at teams of 5 to 100 people.

## Alternatives
Monday.com, Asana and Notion are compared in the README, with no repository named.

## For you
Watch: access through a CLI and agent skills is a good case of AI integration in team tracking.
