# WordPress/phpunit-test-runner

> **Runner for WordPress PHPUnit tests** on a host's infrastructure, with reporting.

## The problem
A host does not know whether its configuration stays compatible with WordPress without running its test suite.

## What it actually does
Prepares a WordPress checkout (Node build included), runs PHPUnit, sends the results to WordPress.org then cleans up. Configuration goes through environment variables, locally or over SSH. A `host-tools/testrunner.sh` script chains everything for cron.

## How it is wired
```mermaid
flowchart TD
  ENV[".env.default"] --> PREP["prepare.php"]
  TR["host-tools/testrunner.sh"] --> PREP
  PREP --> TEST["test.php"]
  TEST --> REP["report.php"]
  REP --> CLEAN["cleanup.php"]
  COMPOSE["compose.yaml"] --> ENTRY["docker/entrypoint.sh"]
  ENTRY --> PREP
```

## Trying it
```bash
cp .env.default .env
source .env
php prepare.php
php test.php
php report.php
php cleanup.php
```

## Cost and gotchas
You need PHP 7.4+, MySQL or MariaDB, Composer, Node 24 and a throwaway database: it is destroyed between tests. The default SSH options disable host key checking.

## What it is not
It is not a theme or plugin tester: it runs the WordPress core suite. Publishing results requires a bot account.

## Alternatives
No alternative named in the README.

## For you
Skip: the tool is aimed at WordPress hosts, unrelated to data or MLOps work.
