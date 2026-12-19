# braedonsaunders/codeflow

> In-browser tool that maps the architecture of a GitHub repository or a local folder.

## The problem
Landing on an unfamiliar codebase without knowing which files depend on what, nor what a change breaks.

## What it actually does
Analyzes a repository (GitHub URL or local folder) and displays a dependency graph, the impact of a modified file, the owners based on git history and an A to F health score. It also spots hard-coded secrets, `eval()` calls and design patterns. A GitHub action generates an SVG map for the README.

## How it is wired
```mermaid
flowchart TD
  A["index.html (interface)"] --> B["API GitHub / fichiers locaux"]
  A --> C["Graphe D3"]
  D["cli/codeflow.mjs"] --> A
  E["card/lib/collect.js"] --> F["card/lib/analyzer.js"]
  F --> G["card/render/card.js"]
```

## Trying it
```bash
git clone https://github.com/braedonsaunders/codeflow.git
open index.html
npx codeflow .
```

## Cost and gotchas
Free, everything runs in the browser. Without a GitHub token, the limit is 60 requests per hour. A token with the `repo` scope is needed for private repositories. The README admits the dependency analysis is heuristic.

## What it is not
Not a rigorous static analyzer: it may miss dynamic imports. Its security scanner does not replace a dedicated tool.

## Alternatives
No alternative named in the README.

## For you
Adopt: to test on an inherited ML repository to find your way around quickly, without installing anything; keep in mind that the results are indicative.
