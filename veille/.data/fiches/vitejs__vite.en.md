# vitejs/vite

> **Build tool** and development server for modern web projects.

## The problem
Classic bundlers start slowly and reload poorly as a project grows.

## What it actually does
A development server serves ES modules on demand with hot replacement.
The build command produces static files with Rolldown.
A typed plugin API extends everything, and `create-vite` generates project skeletons.

## How it is wired
```mermaid
flowchart TD
  cli["vite.js"] --> config["config.ts"]
  cli --> server["server/index.ts"]
  server --> plugins["pluginContainer.ts"]
  server --> ws["ws.ts"]
  server --> optimizer["optimizer/index.ts"]
  cli --> build["build.ts"]
  build --> plugins
```

## Trying it
No command documented in the README: see the documentation.

## Cost and gotchas
Free under MIT. Development and production behaviour follow two different paths.

## What it is not
Not a UI framework or an application server. Without a JavaScript front end, it brings nothing.

## Alternatives
No alternative repository named in the README.

## For you
The default choice if you have to write a small front end to expose a model; otherwise outside your field.
