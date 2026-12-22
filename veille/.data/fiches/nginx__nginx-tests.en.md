# nginx/nginx-tests

> **Perl test suite** for nginx, for developers of the server or its modules.

## The problem
Checking that a modified nginx or a module breaks nothing requires reproducible scenarios.

## What it actually does
Launches a real nginx binary and runs `.t` files with `prove`.
Generates configurations and requests for HTTP, HTTP/2, HTTP/3, stream and mail.
Configured through environment variables, with logs kept for debugging.

## How it is wired
```mermaid
flowchart TD
  TN["lib/Test/Nginx.pm"] --> PR["proxy.t"]
  TN --> H2["Nginx/HTTP2.pm"]
  H2 --> HH["h2.t"]
  TN --> H3["Nginx/HTTP3.pm"]
  H3 --> H3T["h3_proxy.t"]
  TN --> SP["stream_proxy.t"]
```

## Trying it
```bash
TEST_NGINX_BINARY=/path/to/nginx prove .
```

## Cost and gotchas
Perl and an nginx binary required. The tests occupy local ports between 8000 and 8999.
The so-called unsafe tests are disabled by default.

## What it is not
Not a load testing tool.
Not a validator for your production configuration.

## Alternatives
None cited in the README.

## For you
Skip it: useful only if you develop an nginx module.
