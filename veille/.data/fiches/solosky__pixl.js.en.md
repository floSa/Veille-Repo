# solosky/pixl.js

> **Firmware and hardware** reproducing the Pixl.js, to emulate Amiibo figurines over NFC.

## The problem
Using Amiibo requires buying and handling each physical figurine.

## What it actually does
The firmware for the nRF board, in `fw/`, emulates Amiibo tags and displays on an OLED screen.
The schematics in `hw/` describe several board revisions.
Scripts generate the Amiibo database, and a web tool drives the device and publishes the site.
Nintendo keys are not provided.

## How it is wired
```mermaid
flowchart TD
  db["fw/scripts/amiibo_db_gen.py"] --> app["fw/application"]
  comp["fw/components"] --> app
  boot["fw/bootloader"] --> app
  hw["hw/RevA RevB RevC"] --> app
  web["web/src"] --> app
  web --> pages["gh-pages"]
```

## Trying it
No command documented in the README; the documentation is available in Chinese, English and Italian.

## Cost and gotchas
The hardware has to be built or bought. The unlimited scans feature requires a `key_retail.bin` file that the project does not provide.
The README restricts the project to study and excludes commercial use; Amiibo is a Nintendo trademark.

## What it is not
It is not the original Pixl.js but a reproduction.
Nor is it the Espruino JavaScript interpreter of the same name: the README only talks about Amiibo.

## Alternatives
No alternative named in the README.

## For you
Skip: hobby hardware around Amiibo, unrelated to data or AI, with an uncertain legal setting.
