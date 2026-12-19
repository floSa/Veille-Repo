# expressjs/express

> Minimalist web framework for Node.js, for writing HTTP APIs and sites without an imposed structure.

## The problem
Writing a Node HTTP server by hand means redoing routing, parsing and response handling.

## What it actually does
Routing, request and response helpers, content negotiation, cache headers, static files, view rendering with more than 14 template engines. No imposed ORM or engine. Requires Node.js 18 or later.

## How it is wired
```mermaid
flowchart TD
  CL["Client HTTP"] --> S["Serveur HTTP Node"]
  S --> A["Application : application.js"]
  A --> RT["Routeur"]
  RT --> HD["Handlers applicatifs"]
  A --> RQ["request.js / response.js"]
  RQ --> V["view.js : rendu de vues"]
```

## Trying it
```bash
npm install express
npm install -g express-generator@4
express /tmp/foo && cd /tmp/foo
npm install
npm start
```

## Cost and gotchas
Free. The router, the static file serving and the final error handler are external dependencies. The `express-generator@4` generator is a separate package.

## What it is not
Not a structured framework: nothing on validation, authentication or architecture. Nor is it a data/AI tool.

## Alternatives
No alternative named in the README.

## For you
Watch: the Node web reference, but useful only if you write a small JavaScript service to expose a model.
