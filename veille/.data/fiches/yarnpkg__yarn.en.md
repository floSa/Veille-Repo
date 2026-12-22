# yarnpkg/yarn

> **JavaScript package manager** in its 1.x version, kept mostly for the record.

## The problem
Dependency installs that are not reproducible from one machine to another.

## What it actually does
Lock file and deterministic algorithm, local cache and offline mode.
Checksum verification before execution, parallel downloads with resume.
Flattens the dependency tree into `node_modules`.

## How it is wired
```mermaid
flowchart TD
  B["bin/yarn.js"] --> C["src/cli/commands"]
  C --> R["package-resolver.js"]
  R --> LF["src/lockfile"]
  R --> F["src/fetchers"]
  F --> H["package-hoister.js"]
  H --> L["package-linker.js"]
```

## Trying it
No command documented in the README: installation and usage guides are on the site.

## Cost and gotchas
Free. The 1.x branch only receives occasional fixes; development happens in yarnpkg/berry.

## What it is not
Not the current Yarn. The authors recommend migrating rather than staying on 1.x.

## Alternatives
- yarnpkg/berry: the maintained continuation of Yarn.
- npm: cited as inspiration and shipped with Node.
- pnpm: mentioned for its symlink mode.

## For you
Skip: a historical repository, avoid it for a new project in favor of the maintained version.
