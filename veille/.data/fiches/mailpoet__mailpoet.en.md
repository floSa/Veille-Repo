# mailpoet/mailpoet

> **Monorepo of the MailPoet** WordPress newsletter plugin, for those who develop it.

## The problem
Developing an emailing plugin requires a WordPress, an SMTP catcher and reproducible tests.
This repository brings together the code and that environment.

## What it actually does
Contains the PHP core in `mailpoet/lib`, the templates and shared JS packages.
Runs WordPress and Mailpit with wp-env, and the tests with `tests_env`.
Scripts the release build, quality checks and migrations.

## How it is wired
```mermaid
flowchart TD
  PNPM["pnpm-workspace.yaml"] --> PKG["packages/js"]
  PNPM --> LIB["mailpoet/lib"]
  LIB --> VIEWS["mailpoet/views"]
  WPENV[".wp-env.json"] --> LIB
  TENV["tests_env/docker"] --> TESTS["mailpoet/tests"]
  TESTS --> LIB
```

## Trying it
```bash
pnpm bootstrap
pnpm env:start
pnpm qa
```

## Cost and gotchas
Docker Desktop, PHP, Node 24 and pnpm required. `.env` secrets come from an internal vault.
Some test plugins are private; the script tolerates their absence. The README mentions a premium module.

## What it is not
Not the plugin installation guide: this is the development environment.
Not a clear license: none declared in the catalogue.

## Alternatives
None cited in the README.

## For you
Skip it: PHP and WordPress tooling, useful only as an example of a monorepo with containerised tests.
