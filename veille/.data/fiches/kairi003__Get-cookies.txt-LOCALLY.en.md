# kairi003/Get-cookies.txt-LOCALLY

> **Extension that exports your cookies** locally in Netscape or JSON format.

## The problem
Tools like wget or curl need your session, which the browser cannot export.

## What it actually does
Reads the cookies, formats them and saves them to a file.
The author states that no data is sent outside.

## How it is wired
```mermaid
flowchart TD
  MAN["manifest.json"] --> POP["popup.mjs"]
  POP --> GET["get_all_cookies.mjs"]
  GET --> FMT["cookie_format.mjs"]
  FMT --> SAVE["save_to_file.mjs"]
  BLD["scripts/build.js"] --> MAN
```

## Trying it
```bash
npm run build:firefox
```
On Chrome: load the `src` folder in developer mode, or go through the store.

## Cost and gotchas
The exported file is equivalent to your session credentials: protect it and never commit it.

## What it is not
It is not a password manager.
The store version may lag behind.

## Alternatives
None cited in the README.

## For you
Occasionally useful for an authenticated data download, after reading the code.
