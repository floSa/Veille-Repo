# DefinitelyTyped/DefinitelyTyped

> **The community repository of TypeScript type definitions for npm packages.**

## The problem
Many JavaScript libraries do not ship types.
Without them, the editor and compiler do not catch call errors.

## What it actually does
Each `@types/name` package contains declaration files for one library.
You install it and the compiler includes it.
Contributors modify or create packages, tested by type-check, then reviewed with the help of a bot.

## How it is wired
```mermaid
flowchart TD
  C["Contributeur"] --> PR["Pull request"]
  PR --> T["types/"]
  T --> NPM["registre npm"]
  U["Utilisateur TypeScript"] --> NPM
  NPM --> TSC["Compilateur TypeScript"]
```

## Trying it
```bash
npm install --save-dev @types/node
pnpm install
```

## Cost and gotchas
Free. The repository is very large: a blobless clone is advised for contributing.
The types describe an API without guaranteeing they match runtime behaviour.

## What it is not
It is not a library of executable code.
A library written in TypeScript should ship its own types rather than come here.

## Alternatives
None named in the README.

## For you
Skip it as a watch subject: you consume these packages automatically if you write TypeScript, without having to follow the repository.
