# openai/community-plugins

> Community catalog of plugins for Codex, installable as a Git marketplace, for Codex users.

## The problem
Extending Codex with domain skills requires finding, vetting and installing scattered plugins.

## What it actually does
The repository is a marketplace: `.agents/plugins/marketplace.json` lists the plugins, each in `plugins/<name>` with its `.codex-plugin/plugin.json`. It includes Grafana Observability, ReviewOps, Local Review Workbench, React Native to SwiftUI, Autodesk Fusion, Siemens NX, Physical Engineering and PCBA Engineering. Adding the marketplace installs nothing: you install plugin by plugin.

## How it is wired
```mermaid
flowchart LR
  A[Codex] --> B[.agents/plugins/marketplace.json]
  B --> C[plugins/nom-du-plugin]
  C --> D[.codex-plugin/plugin.json]
  C --> E[README.md]
  F[tests/nom-du-plugin] --> C
```

## Trying it
```bash
codex plugin marketplace add openai/community-plugins \
  --ref main \
  --sparse .agents/plugins \
  --sparse plugins
codex plugin add grafana-observability@community-plugins
codex plugin marketplace upgrade community-plugins
```

## Cost and gotchas
Requires Codex and, for most plugins, Node.js 22.19+. Some require third-party licenses (Autodesk, Siemens NX on Windows). Plugins declare Read or Write permissions: review them before installing.

## What it is not
Not a set of plugins audited by OpenAI: the README says to treat each plugin as code you choose to run. The engineering plugins start in synthetic fixture mode.

## Alternatives
No alternative named in the README.

## For you
Watch: useful if you use Codex (Grafana, code review), but most plugins target CAD and physical engineering, far from a data / MLOps profile.
