# hackclub/hackatime

> **WakaTime-compatible coding time tracker, developed by Hack Club.**

## The problem
Measuring your coding time per project requires a service that receives data from editor plugins.
The README gives no further detail.

## What it actually does
A Rails API receives the heartbeats sent by editors.
Background jobs compute leaderboards and exports.
A Svelte interface displays them.

## How it is wired
```mermaid
flowchart TD
  FRONT["app/javascript"] --> CTRL["app/controllers"]
  CTRL --> MOD["app/models"]
  CTRL --> JOB["app/jobs"]
  JOB --> MOD
  MOD --> DB["db/schema.rb"]
  API["swagger/v1"] --> CTRL
```

## Trying it
No command documented in the README; see `DEVELOPMENT.md`.

## Cost and gotchas
Self-hosting means running a Ruby on Rails application and its database. The installer is in a separate repository, hackclub/hackatime-setup.

## What it is not
It is not an editor plugin.
Operations documentation is not in the README.

## Alternatives
None cited; the targeted compatibility is with WakaTime.

## For you
Watch if you want to host your own coding statistics; the README alone does not let you gauge the effort.
