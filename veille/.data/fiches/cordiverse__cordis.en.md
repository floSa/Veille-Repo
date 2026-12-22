# cordiverse/cordis

> **TypeScript meta-programming framework** where everything is a plugin on a shared context.

## The problem
Not documented in the supplied README.

## What it actually does
Going by the code: a core package manages context, fibers, services and events.
A loader and an hmr module hot-reload modules.
Other packages provide http, server, fs and timer.

## How it is wired
```mermaid
flowchart TD
  CX["context.ts"] --> FB["fiber.ts"]
  CX --> SV["service.ts"]
  CX --> EV["events.ts"]
  LD["packages/loader"] --> CX
  HM["packages/hmr"] --> LD
  HT["packages/http"] --> SV
```

## Trying it
No command documented: the README only points to packages/core/README.md.

## Cost and gotchas
Free, MIT licence. With no documentation at the root, learning goes through the code.

## What it is not
Not a ready-to-use application. Nothing in the material supplied ties it to AI.

## Alternatives
None named in the README.

## For you
Skip: a plugin architecture for TypeScript applications, too poorly documented to judge.
