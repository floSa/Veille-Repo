# trailhq/Trail-Code

> Context layer for coding agents: a code map and team learnings stored in the repository.

## The problem
The agent rediscovers the code in every session and may undo a decision nobody passed on to it.

## What it actually does
`trail init` analyzes the repository with tree-sitter (24 languages, no model) into a map of files, functions and callers, refreshed on every change. The Markdown files in `.trail/learnings/` keep decisions, discarded leads and pitfalls, shared through git. `trail check` compares a change against the learnings; `trail team` summarizes the week. Wiring for Claude Code, Cursor, Codex.

## How it is wired
```mermaid
flowchart LR
  CODE["Dépôt de code"] --> MAP["graft/ carte tree-sitter"]
  MAP --> HK["Hooks et outils MCP"]
  HK --> AG["Agent de code"]
  AG --> LRN[".trail/learnings"]
  LRN --> CHK["trail check"]
```

## Trying it
```bash
npm install -g @trailhq/trail-code
trail init
trail note --title "<what it was about>"
trail check
trail team
```

## Cost and gotchas
Node 22.3 or later. Analysis of past sessions uses your Claude Code, hence your quota. The figures cited (46% fewer calls, 33 out of 50 versus 27) come from the authors. Anonymous telemetry can be disabled (`trail telemetry disable`).

## What it is not
Not a server: everything lives in files, the team space is announced as coming. It only saves a learning if you ask it to.

## Alternatives
No alternative named in the README.

## For you
Adopt for team work with coding agents: MIT, works locally, learnings versioned with the code; check the gains on your own repository.
