# neomjs/neo

> Multi-threaded JavaScript application engine for the web, publicly maintained by AI agents under human merge.

## The problem
Heavy grids, Gantt charts and schedulers block the browser's main thread and interfaces freeze.

## What it actually does
A persistent-component engine whose logic runs in workers (application, VDOM, data, canvas, SharedWorker): 514 classes, no runtime dependencies, native ES modules with no transpilation. Grid up to 100,000 rows, Gantt, calendar, scheduler, multi-window docks. Applications are described in JSON. The "Neural Link" lets an agent inspect and modify a live component without reloading the page. The repository is maintained by a team of agents from several vendors, with a human doing the merging.

## How it is wired
Simplified diagram based on the sheet, no diagram provided.
```mermaid
flowchart TD
  A[App Worker] --> B[VDom Worker]
  A --> C[Data Worker]
  A --> D[Canvas Worker]
  A --> E[SharedWorker multi-fenêtres]
  B --> F[Thread principal DeltaUpdates]
  A --> G[Neural Link pour agents]
```

## Trying it
```bash
npx neo-app@latest
```

## Cost and gotchas
Free. Node for the tooling. The engine alone does not require AI; the agent brain lives in separate repositories (neo-agent-brain, neo-agent-institution) and its cloud version is announced, not shipped. The activity figures (1,296 PRs in 30 days) are the project's own.

## What it is not
Not a drop-in equivalent of React: different component and threading model. Not a ready-to-deploy agent product: Agent Institution is at 0.1.0.

## Alternatives
Angular, React, Vue, cited by the README as what the engine claims to replace: far more widespread and better equipped with tooling.

## For you
Worth watching: the idea of agents that inspect and modify a live app is interesting for data dashboards, but the "agent institution" story needs checking before adopting.
