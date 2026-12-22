# CGAL/cgal

> **C++ library** of reliable and efficient computational geometry algorithms, for developers.

## The problem
Floating-point geometric computations produce wrong results on degenerate cases.
Rewriting triangulations or meshes is costly and risky.

## What it actually does
Provides packages such as triangulations, convex hulls, 3D meshes, boolean operations and straight skeletons.
Since version 5.0 it is header-only, with no prior compilation.
Exact number types underpin the kernels.

## How it is wired
```mermaid
flowchart TD
  N["Number_types"] --> K["Kernel_23"]
  K --> T["Triangulation_2"]
  K --> A["Arrangement_on_surface_2"]
  T --> M["Mesh_3"]
  A --> B["Boolean_set_operations_2"]
  I["Installation"] --> K
```

## Trying it
No documented command; the README points to the manual and to the archives released twice a year.

## Cost and gotchas
License not identified by GitHub, detailed in LICENSE.md: read it before any commercial use.
The layout of the Git repository differs from that of the archives.

## What it is not
It is not CAD software nor a Python library.
Mastering it requires a background in computational geometry and generic C++.

## Alternatives
Not documented in the README.

## For you
Worth watching if you work with geospatial data or 3D point clouds: a solid reference, but a high C++ entry cost.
