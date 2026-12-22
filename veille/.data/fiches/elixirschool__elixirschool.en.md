# elixirschool/elixirschool

> **Translated lessons for learning the Elixir language**, for beginner or experienced developers.

## The problem
Learning Elixir in your own language calls for a structured, up-to-date path.

## What it actually does
Hosts the lessons and articles of the ElixirSchool.com site in Markdown.
A script compares versions to spot translations that are behind.
The site code lives in another repository.

## How it is wired
```mermaid
flowchart TD
  EN["lessons/en/"] --> PT["lessons/pt/"]
  EN --> ZH["lessons/zh-hans/"]
  VR["bin/version_report.exs"] --> EN
  VR --> PT
  PO["posts/"] --> C["CONTRIBUTING.md"]
```

## Trying it
```bash
elixir bin/version_report.exs
elixir bin/version_report.exs --lang ja,es
```

## Cost and gotchas
Free, readable online. Elixir is only needed for the script; some translations may be behind.

## What it is not
Not the runnable site: see the school_house repository.

## Alternatives
None named in the README.

## For you
Skip as long as Elixir is not in your stack: it carries little weight in data and AI.
