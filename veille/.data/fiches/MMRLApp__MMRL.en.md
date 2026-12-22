# MMRLApp/MMRL

> **Android manager for Magisk modules**, for users of already rooted devices.

## The problem
Installing and tracking modules from several repositories by hand is painful.

## What it actually does
Manages modules from community repositories with Magisk, KernelSU and APatch.
Installs in batches and resolves dependencies.
Shows the contents of module files, a blacklist and statistics.

## How it is wired
```mermaid
flowchart TD
  APP["app/src"] --> UI["ui/src"]
  APP --> DS["datastore/src"]
  APP --> PLAT["platform/src"]
  PLAT --> HID["hidden-api/src"]
  PLAT --> COMPAT["compat/src"]
  DOC["docs REPO-JSON"] --> APP
```

## Trying it
No command documented in the README.

## Cost and gotchas
Requires a rooted device. Third-party modules have elevated rights: read their contents before installing.

## What it is not
Does not root the device.
The README does not guarantee the safety of the modules distributed by the repositories.

## Alternatives
MRepoApp/MRepo: cited in the credits, a similar repository manager.

## For you
Skip: administration of a rooted phone, outside the data and AI field.
