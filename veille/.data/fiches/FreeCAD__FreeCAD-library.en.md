# FreeCAD/FreeCAD-library

> Community **library** of 3D parts to insert into FreeCAD models.

## The problem
Redrawing screws, bearings or common components for every project wastes time.

## What it actually does
Organises parts by family (mechanical, electronics, architecture, robots) in FCStd, STEP and sometimes STL.
A macro opens a browser inside FreeCAD and inserts a part with a double click.
The same macro helps share your own models through git.

## How it is wired
```mermaid
flowchart TD
  BI["build_index.py"] --> IX["index.html"]
  PK["package.xml"] --> PL["PartsLibrary.FCMacro"]
  PL --> MP["Mechanical Parts"]
  PL --> EP["Electronics Parts"]
  PL --> AR["Architectural Parts"]
```

## Trying it
No documented command. Install `parts_library` from FreeCAD's add-on manager.

## Cost and gotchas
Free but about 5 GB to download.
The README places the parts under CC-BY 3.0: credit the author of each part, found in the commits.

## What it is not
Not an official part of FreeCAD.
The quality and dimensions of the parts are not guaranteed.

## Alternatives
- Library tool of the BIM add-on: experimental online access, without downloading.

## For you
Skip: CAD resources, useful only for mechanical design or 3D printing.
