# polymorphicshade/Tubular

> Android video player abandoned by its author, who points to other projects.

## The problem
not documented in the current README.

## What it actually does
The code describes an Android video playback client.
The README announces the project is stopped for lack of time.
The repository is archived.

## How it is wired
```mermaid
flowchart TD
  root["build.gradle.kts"] --> mod["app/build.gradle.kts"]
  mod --> src["app/src"]
  src --> sch["app/schemas"]
  chk["checkstyle/"] --> src
```

## Trying it
No documented command.

## Cost and gotchas
Free; no more fixes to expect, which matters for a player that depends on online services.

## What it is not
Not a maintained project.
Not a recommended base to start from.

## Alternatives
- InfinityLoop1308/PipePipe: project the author recommends instead.
- Morphe: another solution cited by the author.

## For you
Skip it: abandoned, archived and outside the data or AI field.
