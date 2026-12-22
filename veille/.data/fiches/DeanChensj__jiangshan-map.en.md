# DeanChensj/jiangshan-map

> **Interactive historical atlas of China** with a timeline, for history buffs and AI agents.

## The problem
Placing the sites and borders of Chinese history on a modern map takes several atlases.

## What it actually does
Shows territories, cities, passes and events over 18 periods, from 403 BC to the present day.
Follows the lives of historical figures step by step and offers a placement quiz.
Exposes a local MCP server (`scripts/mcp_server.js`, three tools), a skill for agents and a `window.atlasAPI` API.
Exports GeoJSON for 403 BC to 1948.

## How it is wired
```mermaid
flowchart TD
  SRC["data/sources"] --> BA["scripts/build_atlas.js"]
  BA --> ATL["data/atlas GeoJSON"]
  HTML["index.html"] --> APP["js/app.js"]
  APP --> API["js/atlas_api.js"]
  API --> ATL
  APP --> WRK["workers/feedback"]
```

## Trying it
```bash
git clone https://github.com/DeanChensj/jiangshan-map.git
cd jiangshan-map
python3 -m http.server 8000
docker compose up -d --build
```

## Cost and gotchas
No dependencies or keys. Data and code are under GPL-3.0.
The borders are approximations, as the README says.

## What it is not
Not a reference academic source.
The GeoJSON covers neither the years after 1948 nor the modern provinces layer.

## Alternatives
No alternative named in the README.

## For you
Watch it: exposing a geo-temporal dataset via MCP, skill and a two-parameter URL is a good model to reuse.
