# jasonku09/grill-with-ui

> **Agent skill** that moves the design interrogation from the terminal to a local web page.

## The problem
A long design interview in the terminal quickly gets lost and forces you to answer in order.
Discussing one specific point breaks the thread of the other questions.

## What it actually does
The agent asks questions as cards with options and a recommendation, answered in any order.
A single button sends everything; each question has its own thread, and "Visualize" draws a prototype.
A Node script modifies `state.json` with small patches to spare context, then the agent writes a design document.

## How it is wired
```mermaid
flowchart TD
  a1["SKILL.md"] --> b1["server.mjs"]
  b1 --> b2["page.html"]
  b3["markdown.mjs"] --> b2
  a2["visual-brief.md"] --> a1
  c3["test/server.test.mjs"] --> b1
```

## Trying it
```bash
git clone https://github.com/jasonku09/grill-with-ui ~/Projects/grill-with-ui
ln -s ~/Projects/grill-with-ui ~/.claude/skills/grill-with-ui
node --test test/server.test.mjs
```

## Cost and gotchas
Node 20+ and an agent with shell access; the agent's tokens are at your expense.
In `--lan` mode, the URL with token gives access to the session: treat it like a password.

## What it is not
It is not a standalone application: without a listening agent, submissions stay queued.
Recent project, created in September 2026.

## Alternatives
No alternative named in the README.

## For you
Worth watching: useful for framing a pipeline's architecture with your agent, and small enough (no dependency) to be reviewed before use.
