# gitlabhq/gitlabhq

> **Mirror of GitLab**, a self-hostable Rails platform for code management and CI/CD.

## The problem
Assembling repositories, code review, issues and CI from separate tools costs integration work.

## What it actually does
Repository management with fine-grained permissions, merge requests, CI/CD pipelines, issues, boards and wiki.
Three editions: CE (MIT), EE (proprietary, source-visible) and JiHu for China.
Development happens on GitLab.com, not on GitHub.

## How it is wired
```mermaid
flowchart TD
  U["utilisateur"] --> P["pipelines_controller.rb"]
  U --> G["glql/base_controller.rb"]
  G --> Q["query_service.rb"]
  U --> L["lfs_storage_controller.rb"]
  L --> W["GitLab Workhorse"]
  L --> O["stockage objet"]
  P --> D["PostgreSQL"]
```

## Trying it
```bash
cp config/puma.example.development.rb config/puma.rb
```
The recommended installation uses the Omnibus packages; development uses the GDK.

## Cost and gotchas
Heavy stack (Ruby 3.3, PostgreSQL 16.5, Redis 6). EE features are paid.
Read LICENSE: the `/ee` folder is not free software.

## What it is not
Not the canonical repository: do not submit issues or merge requests there.
Not a tool you install from this clone for simple use.

## Alternatives
- gitlab-foss: mirror without proprietary code.

## For you
Keep an eye on it: the built-in CI/CD is relevant to MLOps, but you go through the official packages or GitLab.com, not this mirror.
