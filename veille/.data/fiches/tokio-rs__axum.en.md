# tokio-rs/axum

> **Rust web framework** built on handlers and extractors, for API developers.

## The problem
Routing requests and extracting data from them by hand, in Rust, requires a lot of repetitive code.

## What it actually does
According to the code: the server passes the request to the router, then to the middlewares and the handler.
The handler's arguments are extractors; the result becomes a response through `IntoResponse`.
`axum-extra` and `axum-macros` add extractors and diagnostics.

## How it is wired
```mermaid
flowchart TD
  S["serve.rs"] --> R["path_router.rs"]
  R --> M["from_fn.rs"]
  R --> H["handler"]
  H --> E["extract"]
  E --> C["axum-core"]
  H --> I["into_response.rs"]
```

## Trying it
No command documented in the text provided.

## Cost and gotchas
Free, but requires knowing Rust. The provided README contains only a pointer to `axum/README.md`.

## What it is not
Not a full framework with database and authentication.
This sheet is based on the code, not on the documentation.

## Alternatives
No alternative named in the README.

## For you
Worth watching: an option for serving an inference API in Rust, but the material provided does not allow judging it further.
