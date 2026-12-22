# tldraw/tldraw

> **A React SDK for building infinite canvas applications, with AI primitives.**

## The problem
Writing a whiteboard with selection, arrows, collaboration and export is a big job.

## What it actually does
The component provides an extensible drawing and diagram editor, drivable through an API.
Multiplayer synchronization can be self-hosted.
Starter kits cover agents, workflows, chat and image pipelines.

## How it is wired
```mermaid
flowchart TD
  U["Utilisateur"] --> APP["TlaEditor.tsx"]
  APP --> ED["Editor Runtime"]
  ED --> CAN["DOM Canvas"]
  APP --> SYNC["sync-worker/worker.ts"]
  SYNC --> DB["SQLiteSyncStorage.ts"]
  LIC["License State"] --> ED
```

## Trying it
```bash
npm i tldraw
npx create-tldraw@latest
```

## Cost and gotchas
The starter kits are under MIT, but the SDK license is not identified and the code manages a license state that gates features: read it before any commercial use.
Local development requires Node 20.

## What it is not
Not a ready-to-install drawing tool: it is a building block for React developers.
The AI features are primitives; the model remains your responsibility.

## Alternatives
None named in the README.

## For you
Worth watching: interesting for a visual agent or annotation interface, provided the license suits.
