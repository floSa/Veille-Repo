# FreeBSD-Ask/FreeBSD-Ask

> **Free book in Chinese about FreeBSD, from installation to the kernel.**

## The problem
FreeBSD documentation in Chinese lacks a complete, structured path.

## What it actually does
Numbered Markdown chapters: installation, networking, ZFS, firewall, jails, AI.
Published as a VitePress site, with PDF and EPUB versions.

## How it is wired
```mermaid
flowchart TD
  C1["chapitres de base"] --> SU["SUMMARY.md"]
  C2["ZFS et pare-feu"] --> SU
  C3["chapitres IA"] --> SU
  SU --> CF[".vitepress/config.mts"]
  CF --> LY["theme/Layout.vue"]
  FL["annexes"] --> SU
```

## Trying it
No documented command: read online or as PDF and EPUB.

## Cost and gotchas
Fourth edition in progress, unstable structure; Chinese language.
CC BY 4.0, with parts taken from the FreeBSD documentation under its own license.

## What it is not
Not the official documentation of the FreeBSD project.
Not a final version.

## Alternatives
No alternative repository named in the README.

## For you
Skip: your training environments run on Linux, and the text is in Chinese.
