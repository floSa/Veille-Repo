# jd-opensource/micro-app

> JD's **micro-frontend framework** that embeds web applications like components.

## The problem
Combining several independent front-end applications in one page causes JavaScript and style conflicts.

## What it actually does
A `<micro-app>` element loads the sub-application from its URL. JavaScript sandbox, style and element isolation, preloading, resource address completion, plugins and communication. Independent of the front-end framework.

## How it is wired
```mermaid
flowchart TD
  IDX["src/index.ts"] --> CRE["src/create_app.ts"]
  CRE --> MGR["src/app_manager.ts"]
  CRE --> SRC["src/source"]
  CRE --> SBX["src/sandbox"]
  CRE --> INT["src/interact"]
```

## Trying it
```bash
yarn add @micro-zoe/micro-app
```
Then call `microApp.start()` at the application's entry point.

## Cost and gotchas
Free. Sub-applications must allow CORS. Proxy is required: no IE. CustomElements may need a polyfill.

## What it is not
It is not a build system nor a security protection: the sandbox serves functional isolation.

## Alternatives
None named in the README.

## For you
Enterprise front-end architecture, unrelated to data or MLOps.
