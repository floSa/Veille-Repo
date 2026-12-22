# pasky/speedread

> **A terminal filter that displays a text word by word for fast reading.**

## The problem
Eyes waste time moving across the page.

## What it actually does
Reads standard input and presents one word at a time, aligned on the optimal recognition point.
Adjustable speed in words per minute, 250 by default.
Keys to slow down, speed up and pause.
A zsh plugin makes it easier to call.

## How it is wired
```mermaid
flowchart TD
  T["tea.txt"] --> S["stdin"]
  S --> P["speedread script Perl"]
  Z["speedread.plugin.zsh"] --> P
  R["README.md"] -.-> P
```

## Trying it
```bash
cat tea.txt | ./speedread -w 250
```

## Cost and gotchas
Free. The mutt recipe does not handle non-ASCII characters, which is a problem for French.

## What it is not
It is not a reader with rewind: searching backward and forward is on the to-do list.

## Alternatives
- OpenSpritz: the same idea in a web context.
- spritz-js: another web variant.

## For you
Skip: a little-active reading gadget, with no role in a data or AI workflow.
