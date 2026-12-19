# laravel/rust

> Skeleton of a full-stack Laravel web framework written in Rust, with an Inertia frontend in React or Vue.

## The problem
Laravel developers want the same productivity (routing, ORM, jobs) on the Rust side.

## What it actually does
The repository is an application skeleton: `main.rs` starts the application in `app.rs`, which mounts the web routes, handlers and an Inertia middleware. The handlers rely on models and migrations, and render React or Vue pages compiled by Vite. Skills guide the agents. The README announces routing, validation, ORM, migrations, jobs and real-time broadcasting.

## How it is wired
```mermaid
flowchart TD
  A["src/main.rs"] --> B["src/app.rs"]
  B --> C["src/routes/web.rs"]
  C --> D["src/http/handlers/welcome.rs"]
  C --> E["handle_inertia_requests.rs"]
  D --> F["src/models/user.rs"]
  E --> G["resources/js/app.tsx"]
  K["vite.config.ts"] --> G
```

## Trying it
No command documented in the README, which points to the installation guide.

## Cost and gotchas
Free, MIT. Rust and Node (for Vite) are needed based on the repository structure, with no mention in the README. Repository created in October 2026: young.

## What it is not
Not a rewrite ready to replace PHP Laravel: the README gives no indication of compatibility with existing PHP applications.

## Alternatives
No alternative named in the README.

## For you
Watch: this is web, not data; revisit only if you want to expose Rust services with an integrated front end.
