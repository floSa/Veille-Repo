# ActivityWatch/aw-webui

> ActivityWatch's **Vue web interface**, which shows time spent per application and site.

## The problem
Raw activity events cannot be read as they are.
You need queries, categories and charts.

## What it actually does
Builds queries, calls `aw-server` and displays the results as visualisations.
Lets you categorise with regex rules, with preloadable category sets.
Packaged by Vite, covered by unit and end-to-end tests.

## How it is wired
```mermaid
flowchart TD
  idx["index.html"] --> main["src/main.ts"]
  main --> views["src/views"]
  views --> comp["src/components"]
  views --> viz["src/visualizations"]
  views --> q["src/queries.ts"]
  q --> util["src/util"]
```

## Trying it
```bash
aw-server --testing
npm install
npm run serve
```

## Cost and gotchas
Requires an ActivityWatch server and a CORS configuration in development.
Category regexes must be compatible with both JavaScript and Python.

## What it is not
Not the collector: the watchers and the server are elsewhere.
A development version may be incompatible with an old server.

## Alternatives
None cited in the README.

## For you
Watch: ActivityWatch gives local time-spent data, usable for personal analysis.
