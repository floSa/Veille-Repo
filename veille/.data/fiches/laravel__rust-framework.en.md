# laravel/rust-framework

> Core of a full-stack Laravel web framework for Rust, aimed at web application developers.

## The problem
Laravel developers moving to Rust have no complete framework with routing, ORM and jobs ready to use.

## What it actually does
This repository contains the framework's core code. The README announces routing, validation, sessions and multi-backend cache, ORM, migrations, background jobs, concurrent tasks, durable workflows, real-time broadcasting and front-end integration via Inertia. Installation is done from the main "Laravel for Rust" repository, not provided here.

## How it is wired
Simplified diagram based on the sheet, no diagram provided.
```mermaid
flowchart TD
  A["Application"] --> B["Routage"]
  B --> C["Validation"]
  B --> D["ORM + migrations"]
  B --> E["Jobs et workflows"]
  B --> F["Inertia"]
```

## Trying it
No command documented in this repository: the README points to the main repository's installation guide.

## Cost and gotchas
Free. The Rust toolchain is needed (not specified in the README). This repository is not the entry point for building an application.

## What it is not
Not the repository to clone to start a project. Not a data or AI tool. Nothing is documented about maturity or versions.

## Alternatives
No alternative named in the README.

## For you
Ignore: a Rust web framework unrelated to a data / AI / MLOps profile, and the README says nothing verifiable about maturity.
