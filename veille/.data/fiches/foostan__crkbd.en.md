# foostan/crkbd

> **Hardware designs for the Corne split keyboard, to build yourself, with assembly guides.**

## The problem
Building a split keyboard requires consistent circuit boards, plates, case and instructions.

## What it actually does
Publishes the KiCad boards, manufacturing files, plates and STEP cases.
Offers variants of a column-staggered 3x6 keyboard with 3 thumb keys, for Cherry MX or Kailh Choc switches.
Provides assembly guides in Japanese and English.

## How it is wired
```mermaid
flowchart TD
  lib["pcbs/common"] --> cherry["corne-cherry v4"]
  lib --> choco["corne-chocolate v4"]
  cherry --> fab["fichiers JLCPCB"]
  choco --> fab
  cad["cases STEP"] --> print["impression 3D"]
  docs["docs"] --> user(("Monteur"))
  fab --> user
```

## Trying it
No command documented in the README.

## Cost and gotchas
Components, boards and case to be bought; CC-BY-4.0 license.
The v4 can freeze under electromagnetic interference, often a nearby phone.

## What it is not
Not a keyboard sold assembled, nor a firmware.
The solder-it-yourself v4 versions are not yet published.

## Alternatives
No alternative named in the README; Helix is cited there as the design basis.

## For you
Skip it for work: it is a hardware building project, of personal interest only.
