# flutter/agent-plugins

> Skills, rules and MCP configuration from the Flutter team, for coding agents.

## The problem
A generalist agent applies Flutter conventions poorly and gets repetitive tasks wrong.

## What it actually does
It bundles skills for tests, widget previews, layout, architecture, routing, translation and HTTP.
Each skill is a folder of files describing how to carry out a task with the tools.
Plugin manifests target Claude, Codex and Cursor.

## How it is wired
```mermaid
flowchart TD
  agent["Agent de code"] --> meta["plugin.json"]
  meta --> skills["skills/"]
  meta --> rules["rules/"]
  skills --> test["flutter-add-widget-test"]
  skills --> fix["flutter-fix-layout-issues"]
  test --> proj["Projet Flutter"]
```

## Trying it
No command documented: the README points to the installation guide specific to each agent.

## Cost and gotchas
Free under BSD-3-Clause; the agent used may be paid.

## What it is not
Not an agent nor a Flutter SDK.
No figure measures the announced reduction in errors.

## Alternatives
None named in the README, which only mentions the Dart skills separately.

## For you
Watch it as a model for splitting skills by task, useful for writing your own, even without doing Flutter.
