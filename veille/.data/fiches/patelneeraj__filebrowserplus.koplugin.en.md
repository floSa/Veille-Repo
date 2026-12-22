# patelneeraj/filebrowserplus.koplugin

> **KOReader plugin running File Browser on an e-reader to manage files over Wi-Fi.**

## The problem
Transferring books and configurations to an e-reader often requires a cable.

## What it actually does
Starts the File Browser binary from KOReader with configurable port, folder and authentication.
Lets you upload, download, delete and edit from a browser.
Adds automatic shutdown, startup with KOReader and password reset.

## How it is wired
```mermaid
flowchart TD
  meta["_meta.lua"] --> main["main.lua"]
  main --> fb["filebrowser ARMv7"]
  fb --> user["Navigateur Wi-Fi"]
  rd["README.md"] --> main
  lic["LICENSE AGPLv3"] --> fb
```

## Trying it
No command documented. Copy `filebrowserplus.koplugin` into `koreader/plugins/`.

## Cost and gotchas
Known default password (`admin12345678`) to be changed; ARMv7 binary only.
Archived project, as is File Browser on which it depends, according to the author.

## What it is not
Not a maintained project: no fixes, including security ones.
Not a server to expose outside the local network.

## Alternatives
- FileSync: KOReader wireless manager still in development.
- Zen-FM: another active option cited by the author.

## For you
Skip: abandoned repository and unrelated to data; the author himself points elsewhere.
