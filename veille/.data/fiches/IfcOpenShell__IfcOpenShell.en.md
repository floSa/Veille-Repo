# IfcOpenShell/IfcOpenShell

> **A library and tools to read, write and process IFC building models.**

## The problem
The IFC format is complex and its geometry hard to compute.
Without a library, extracting data from a model remains tied to proprietary software.

## What it actually does
A C++ core parses IFC2x3, IFC4 and IFC4x3 and computes the geometry, exposed in Python.
Around it: IfcConvert, ifctester (IDS audit), ifcclash, ifcdiff, ifccsv, and Bonsai, a Blender extension.
An MCP server (ifcmcp) lets you query and modify a model.

## How it is wired
```mermaid
flowchart TD
  parse["src/ifcparse/"] --> geom["src/ifcgeom/"]
  parse --> py["src/ifcopenshell-python/"]
  geom --> py
  py --> bon["src/bonsai/"]
  py --> tester["src/ifctester/"]
  cmk["cmake/CMakeLists.txt"] --> parse
```

## Trying it
No installation command is written in the README; it points to the C++ and Python documentation.

## Cost and gotchas
Free; the library is LGPL but Bonsai and ifcsverchok are GPL-3.0.
Compiling the C++ is heavy; 2,130 open issues.

## What it is not
It is not standalone CAD software: graphical editing goes through Blender.
Extended geometry is only announced for IFC2x3 and IFC4.

## Alternatives
No alternative named in the README.

## For you
Worth watching: it is the Python gateway to building data, with an MCP server, useful only if an assignment touches BIM.
