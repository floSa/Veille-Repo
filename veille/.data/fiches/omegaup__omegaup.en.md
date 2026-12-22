# omegaup/omegaup

> **Educational programming contest platform with automatic grading.**

## The problem
Teaching programming at scale requires grading and running code safely.

## What it actually does
Web application with a PHP API, a database and contests, used in Latin America. The grader and the sandbox are in other repositories. Scripts handle cron, pipelines and AI workers.

## How it is wired
```mermaid
flowchart TD
  WW["frontend/www"] --> SV["frontend/server"]
  SV --> DB["frontend/database"]
  CR["stuff/cron"] --> DB
  PL["stuff/pipelines"] --> SV
  AI["stuff/ai_editorial_worker"] --> SV
  DK["Dockerfile.frontend"] --> SV
```

## Trying it
```bash
git clone --recurse-submodules https://github.com/YOURUSERNAME/omegaup
cd omegaup
corepack enable
pnpm install
pnpm test
```

## Cost and gotchas
Heavy development environment, described in a separate guide. The README announces BSD, not identified by GitHub.

## What it is not
This repository alone does not judge code: you need quark and omegajail. It is not a quick-install kit.

## Alternatives
None cited in the README.

## For you
Skip unless you teach or contribute; the editorial AI workers are a case to look at out of curiosity.
