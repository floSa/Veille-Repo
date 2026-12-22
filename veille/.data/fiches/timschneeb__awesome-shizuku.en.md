# timschneeb/awesome-shizuku

> **List of Android applications** using Shizuku for elevated privileges without root.

## The problem
Applications using Shizuku are scattered, and several forks of Shizuku coexist.

## What it actually does
Sorts applications by category: AI agents, audio, automation, customization, development.
Indicates the license of each, and separates closed or archived applications.
Scripts check links and synchronize translations.
It also exists as an app store, ShizuStore.

## How it is wired
```mermaid
flowchart TD
  readme["README.md"] --> closed["pages/CLOSED_SOURCE.md"]
  readme --> arch["pages/ARCHIVED.md"]
  lint["scripts/lint.py"] --> readme
  links["scripts/check_links.py"] --> readme
  sync["scripts/sync_translations.py"] --> cn["README_cn.md"]
```

## Trying it
No command documented: the list is read online.

## Cost and gotchas
Free to browse; some applications are paid or proprietary.
According to the README, the official Shizuku application no longer works on Android 17: uninstall before installing a fork.

## What it is not
Not a security audit: the listed applications receive ADB rights, to be checked one by one.

## Alternatives
None cited in the part read (truncated README).

## For you
Skip it, unless you are curious about the section on AI agents that drive a phone: it is an Android directory, not a data tool.
