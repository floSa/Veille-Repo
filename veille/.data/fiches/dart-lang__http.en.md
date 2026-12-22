# dart-lang/http

> Dart monorepo of HTTP and WebSocket clients for mobile, desktop and browser.

## The problem
Each platform has its own network stack. Without a common API, Dart code has to be rewritten per target.

## What it actually does
The `http` package exposes a composable Future-based API, identical on all platforms. `cupertino_http`, `cronet_http` and `ok_http` plug the native clients in behind this API. Other packages cover HTTP/2 and WebSockets, and conformance tests check the implementations.

## How it is wired
```mermaid
flowchart TD
  HTTP["pkgs/http"] --> CUP["pkgs/cupertino_http"]
  HTTP --> CRON["cronet_http et ok_http"]
  HTTP --> H2["pkgs/http2"]
  CONF["http_client_conformance_tests"] --> HTTP
  EX["pkgs/flutter_http_example"] --> HTTP
  MONO["mono_repo.yaml"] --> CI["tool/ci.sh"]
```

## Trying it
No command documented in this README.

## Cost and gotchas
Free, BSD-3-Clause. You need Dart or Flutter; the native implementations are separate Flutter plugins to add yourself.

## What it is not
It is not a web server nor a business API client with built-in authentication. The README is a package index, not a tutorial.

## Alternatives
No external one named in the README.

## For you
Skip it in data and MLOps: a basic library for Dart applications, of no interest outside Flutter.
