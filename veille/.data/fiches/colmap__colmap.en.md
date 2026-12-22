# colmap/colmap

> **3D reconstruction pipeline from images, for vision researchers and engineers.**

## The problem
Recovering camera poses and scene geometry from photos is complex to assemble.

## What it actually does
Extracts and matches features, stores them in a database, then reconstructs poses and a sparse point cloud (incremental, global or hierarchical SfM). The dense stage produces depth maps, fusion and meshing. Graphical, command-line and Python interfaces.

## How it is wired
```mermaid
flowchart TD
  EXT["feature_extraction.cc"] --> DB["database_sqlite.cc"]
  MAT["feature_matching.cc"] --> DB
  DB --> SFM["incremental_pipeline.cc"]
  SFM --> UND["undistorters.cc"]
  UND --> PM["patch_match.cc"]
  PM --> FU["fusion.cc"]
  FU --> MESH["poisson_meshing.cc"]
```

## Trying it
```bash
conda install colmap
```

## Cost and gotchas
Free. CUDA wheels available (`pycolmap-cuda12`), AMD via compilation. Third-party dependencies have their own licences.

## What it is not
Not a turnkey photogrammetry service or a neural model. Quality depends on the images supplied.

## Alternatives
None named in the README.

## For you
The reference for preparing camera poses before any 3D reconstruction or neural rendering work.
