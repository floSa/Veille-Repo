# Kanscape/Novella

> **Unofficial iOS client** for a light novel platform, in React Native.

## The problem
Reading the service on mobile without a native application. The README explains nothing further.

## What it actually does
pnpm monorepo: Expo application for iOS, platform-independent packages for the API client, core and reading engine, Swift modules for the Readium reader. The former Flutter version is on an archive branch.

## How it is wired
```mermaid
flowchart TD
  L["_layout.tsx"] --> R["reader-screen.tsx"]
  R --> H["use-reader-chapter.ts"]
  H --> C["services/client.ts"]
  C --> API["packages/api-client"]
  H --> ENG["packages/reader-engine"]
  R --> RD["NovellaReadiumView.swift"]
```

## Trying it
No documented command; the README points to CONTRIBUTING.md (Expo Development Build).

## Cost and gotchas
Free, AGPL-3.0 with additional terms and trademark rules. The iOS environment and Node are required.

## What it is not
It is not a maintained project: the repository is archived. It does not provide the novels either.

## Alternatives
None cited in the README.

## For you
Skip: archived repository and a reading application unrelated to your work.
