# Unity-Technologies/unity-agent-plugin

> **Official Unity plugin** for coding agents, with game development skills.

## The problem
A coding agent knows little about up-to-date Unity practices.

## What it actually does
Provides skills on packages, UI, physics, audio, URP rendering, multiplayer and monetisation.
The agent only loads a skill if the request calls for it.
Scripts synchronise the Claude and Codex manifests.

## How it is wired
```mermaid
flowchart TD
  META["plugin-metadata.json"] --> SYNC["sync-manifests.mts"]
  SYNC --> CL[".claude-plugin"]
  SYNC --> CDX[".codex-plugin"]
  CHK["check-skill-frontmatter.mjs"] --> SK["using-unity/SKILL.md"]
  SK --> REF["references"]
```

## Trying it
No command in the README, which points to the full README.

## Cost and gotchas
Requires a coding agent and Unity, some of whose services are paid. The monetisation skills push toward Unity's offer.

## What it is not
Not an engine or an agent. No measure of the skills' effectiveness is provided.

## Alternatives
None named in the README.

## For you
Worth watching: a good model of how to organise lazily loaded skills, worth copying even if you do not make games.
