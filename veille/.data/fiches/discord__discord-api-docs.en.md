# discord/discord-api-docs

> **Sources of Discord's developer documentation**, published with Mintlify.

## The problem
Writing a bot without an up-to-date API reference leads to errors.

## What it actually does
From the code: MDX pages on resources, events, interactions and the Social SDK.
`docs.json` drives the site.
Tools check the build and generate the SDK references with doxygen.

## How it is wired
```mermaid
flowchart TD
  CFG["docs.json"] --> RES["developers/resources"]
  CFG --> EV["developers/events"]
  CFG --> INT["developers/interactions"]
  SDK["discord-social-sdk"] --> DOX["tools/doxygen"]
  CHK["checkBuild.ts"] --> CFG
```

## Trying it
```bash
npm i -g mintlify
mintlify dev
```

## Cost and gotchas
Free, under CC-BY-SA-4.0 (share alike). Local preview on port 3000.

## What it is not
It is neither the API nor a client library.
The README only covers local preview and mutual help.

## Alternatives
None named in the README.

## For you
Skip it: read the site if you build an alert bot, the repository is only for contributing.
