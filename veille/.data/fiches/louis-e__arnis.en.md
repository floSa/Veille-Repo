# louis-e/arnis

> **Minecraft world generator** from real places, with a graphical interface and command line.

## The problem
Recreating a real city or terrain by hand in Minecraft takes forever.

## What it actually does
You pick a rectangle on the map. The tool fetches OpenStreetMap and elevation data, projects the coordinates, generates terrain, buildings, trees and structures, then writes a Java, Bedrock or Luanti world. A telemetry module exists.

## How it is wired
```mermaid
flowchart TD
  G["gui.rs / args.rs"] --> R["retrieve_data.rs"]
  R --> O["osm_parser.rs"]
  R --> E["elevation/"]
  O --> T["map_transformation/"]
  T --> P["element_processing/"]
  E --> GR["ground_generation.rs"]
  P --> W["world_editor/"]
  GR --> W
```

## Trying it
```bash
cargo run --release
nix run github:louis-e/arnis -- --output-dir=YOUR_PATH/.minecraft/saves --bbox="min_lat,min_lng,max_lat,max_lng"
```

## Cost and gotchas
Free under Apache-2.0. A Minecraft saves folder is needed; a privacy policy is published.

## What it is not
Not a faithful copy: the result depends on OpenStreetMap coverage and elevation data.

## Alternatives
Not documented.

## For you
Worth watching for its geospatial processing chain, instructive if you handle OpenStreetMap and elevations.
