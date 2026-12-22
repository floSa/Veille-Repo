# IHP-GmbH/IHP-Open-PDK

> **An open design kit** in 130 nm BiCMOS for designing analog and RF chips.

## The problem
Foundry design kits are generally closed.
Without them, it is impossible to design a manufacturable circuit with free tools.

## What it actually does
It ships logic cells, I/O, SRAM, primitive devices and SPICE models for the SG13G2 process.
It includes DRC and LVS rules for KLayout and Magic, symbols for xschem and Qucs-S, and OpenEMS tutorials.
The tree separates references, tools, documentation and tests, driven by Makefiles.

## How it is wired
```mermaid
flowchart TD
  PDK["ihp-common/pdk.mk"] --> MK1["Makefile.sg13g2"]
  MK1 --> REF1["libs.ref GDS LEF Liberty"]
  MK1 --> TECH1["libs.tech KLayout Magic ngspice"]
  QA1["libs.qa tests"] --> REF1
  DOC1["libs.doc"] --> TECH1
  VER["versions.txt"] --> TECH1
```

## Trying it
No commands in the README: it points to the installation guide and ReadTheDocs.

## Cost and gotchas
Free, but fabrication goes through the IHP foundry.
The tested tool versions are listed in `versions.txt`. The content is declared as a preview.

## What it is not
It is not a production-ready kit, according to IHP.
It is not a CAD tool: it is data for third-party tools.

## Alternatives
None named in the README.

## For you
Skip it, since this is integrated circuit design, outside the data and AI field.
