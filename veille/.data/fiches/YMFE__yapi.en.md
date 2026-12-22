# YMFE/yapi

> **Self-hosted API management platform** with mocks and tests, for development teams.

## The problem
API contracts circulate in outdated documents.
The front end waits for the back end to be ready.

## What it actually does
Defines responses with Json5 and Mockjs, manages permissions per project.
Debugs requests like Postman, runs tests with assertions and serves mocks.
Imports Postman, HAR and Swagger; plugins add advanced mock and a wiki.

## How it is wired
```mermaid
flowchart TD
  CI["client/containers"] --> RO["server/router.js"]
  AP["server/app.js"] --> RO
  RO --> CN["server/controllers"]
  CN --> MO["server/models"]
  AP --> MS["mockServer.js"]
  PX["exts plugins"] --> CN
```

## Trying it
```bash
npm install -g yapi-cli --registry https://registry.npm.taobao.org
yapi server
```

## Cost and gotchas
Node 7.6+ and MongoDB 2.6+. The default password `ymfe.org` must be changed.
The npm registry shown is old and the last push dates from August 2024.

## What it is not
Not an API gateway: it documents and simulates, it does not route production traffic.
Documentation in Chinese, and 1,625 open issues.

## Alternatives
No alternative named in the README.

## For you
Skip it: a barely active project with old dependencies, risky for a new deployment.
