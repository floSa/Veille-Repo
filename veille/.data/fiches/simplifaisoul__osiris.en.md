# simplifaisoul/osiris

> Open-intelligence web dashboard: flights, cameras, earthquakes, conflicts and news on a map.

## The problem
Public sources on the global situation (air traffic, earthquakes, fires, news) are scattered across separate sites.

## What it actually does
A Next.js 16 app with a MapLibre map (WebGL) and 16 layers: OpenSky flights, USGS earthquakes, NASA fires, public cameras, 23 news feeds, weather, CVEs. It adds investigation tools (DNS, WHOIS, crypto wallet tracing, OFAC sanctions search) and an "OI" forecasting engine using your own model key, plus an MCP server. A port scanner is also present, through an external backend.

## How it is wired
```mermaid
flowchart TD
  UI["Client MapLibre GL"] --> API["Routes API Next.js"]
  API --> FL["/api/flights"]
  API --> EQ["/api/earthquakes"]
  API --> OS["/api/osint/*"]
  API --> OI["/api/oi et /api/mcp"]
  API --> EXT["OpenSky, USGS, NASA, NVD"]
```

## Trying it
```bash
git clone https://github.com/simplifaisoul/osiris.git
cd osiris
npm install
npm run dev
docker compose up -d
```

## Cost and gotchas
The basic feeds need no key; a few sources do (FIRMS, OpenSky, N2YO, AIS). The RECON module returns 503 without `SCANNER_URL`. The list of conflict zones is maintained by hand and not measured.

## What it is not
Not a production tool despite the README's qualifier: aggregation of public sources, with possibly inaccurate data. The scanner is not the main function.

## Alternatives
No alternative named in the README (it cites Pythia and MiroFish as inspirations).

## For you
Worth watching: an interesting demo of open-feed aggregation and MCP, but for personal watch use, not a reference data tool.
