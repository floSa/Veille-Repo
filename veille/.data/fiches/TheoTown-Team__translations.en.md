# TheoTown-Team/translations

> **Android translation files** for the game TheoTown, whose community contributions are ending.

## The problem
A game released in several languages has to centralise its translated strings.

## What it actually does
Stores one `strings.xml` per language in `values-xx` folders.
Fetches the reference file with a `grab.sh` script.
Announces the move to in-house translation management.

## How it is wired
```mermaid
flowchart TD
  GW["grab_wrapper.bat"] --> GS["grab.sh"]
  GS --> EN["values/strings.xml"]
  EN --> FR["values-fr/strings.xml"]
  EN --> DE["values-de/strings.xml"]
  EN --> JA["values-ja/strings.xml"]
```

## Trying it
No command documented.

## Cost and gotchas
No licence declared: reusing the strings is not explicitly allowed.
Translation pull requests are no longer wanted; corrections go by e-mail.

## What it is not
Not the game's code.
The APKs are now in another repository.

## Alternatives
None cited in the README.

## For you
Skip: without a licence, it is not even a parallel corpus you can cleanly use.
