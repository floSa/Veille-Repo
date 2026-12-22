# bootdotdev/bootdev

> **Command-line tool for validating Boot.dev lessons from your terminal.**

## The problem
A course platform's hands-on exercises run locally.
There needs to be a way to check and submit them.

## What it actually does
The command logs into the Boot.dev account and fetches the lesson.
It runs checks on commands and HTTP requests, then sends the result to the API.
Configuration lets you change the tests' base URL and the colors.

## How it is wired
```mermaid
flowchart TD
  main["main.go"] --> root["cmd/root.go"]
  root --> login["cmd/login.go"]
  root --> run["cmd/run.go"]
  run --> cl["client/lessons.go"]
  run --> runner["checks/runner.go"]
  runner --> rd["render/render.go"]
```

## Trying it
```bash
go install github.com/bootdotdev/bootdev@latest
bootdev login
bootdev run
bootdev submit
```

## Cost and gotchas
You need a Go toolchain and a Boot.dev account; course pricing is not documented in the README.
The tool forces an update before logging in or submitting.

## What it is not
It is not a generic test runner: it only serves Boot.dev lessons.
It provides no course content.

## Alternatives
No alternative named in the README.

## For you
Skip unless you take Boot.dev courses: the tool has no use outside their platform.
