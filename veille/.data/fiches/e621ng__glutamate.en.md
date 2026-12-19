# e621ng/glutamate

> Source code of the e621.net site, for developers who want to study it or contribute.

## The problem
Contributing to a large community site requires a reproducible development environment.

## What it actually does
Web application served by Docker Compose (Ruby/Rails, PostgreSQL, OpenSearch, based on README mentions). A script creates a local admin account and generates sample content. Parallel Ruby tests (rspec), JS tests (vitest), rubocop and eslint linters. Dev Container provided.

## How it is wired
Simplified diagram based on the sheet, no diagram provided.
```mermaid
flowchart TD
  A["docker compose"] --> B["Application e621"]
  B --> C["PostgreSQL"]
  B --> D["OpenSearch"]
  E["rspec / vitest"] --> B
  F["populate"] --> C
```

## Trying it
```bash
cp .env.sample .env
docker compose run --rm e621 /app/bin/setup
docker compose up
```

## Cost and gotchas
Free. In production, 4 GB of RAM minimum and a database server recommended beyond one hundred thousand posts. The local admin account uses a public password: do not reuse it in production. License not identified by GitHub.

## What it is not
Not a turnkey installation: no production script, you have to split the steps according to your infrastructure. The site's content is not included.

## Alternatives
No alternative named in the README.

## For you
Ignore: a community web application unrelated to data or MLOps, with a license to clarify.
