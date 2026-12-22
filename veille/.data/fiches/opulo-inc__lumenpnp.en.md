# opulo-inc/lumenpnp

> **Open-hardware electronic component pick-and-place machine**, for small batches of boards.

## The problem
Placing components on printed circuit boards by hand is slow and error-prone.

## What it actually does
Publishes the machine's FreeCAD plans, KiCad boards, bill of materials and OpenPnP configuration.
Compatible feeders have their own separate repository.
Exports (STL, PDF schematics, binaries) are attached to the releases.

## How it is wired
```mermaid
flowchart TD
  AS["src/assembly.FCStd"] --> FD["src/FDM"]
  AS --> OT["src/OTS"]
  MB["mobo.kicad_sch"] --> LB["lib/kicad"]
  CH["src/CHA"] --> MB
  OP["openpnp/machine.xml"] --> VS["vision-settings.xml"]
  BOM["bom.json"] --> OT
```

## Trying it
No documented command; the README points to the wiki.

## Cost and gotchas
Hardware to buy from Opulo or build yourself, with 3D-printed parts. Licence not identified by GitHub.

## What it is not
Not software: control goes through OpenPnP. Building it yourself takes time and mechanical and electronics skills.

## Alternatives
None named in the README.

## For you
Skip for data or AI: an electronics workshop project, relevant only if you make boards.
