# shane-mason/FieldStation42

> Cable **television simulator** with a programmed schedule, for Raspberry Pi or Linux.

## The problem
On-demand choice is tiring, and nobody wants to recreate by hand a schedule with commercials and branding.

## What it actually does
It builds schedules with time slots, marathons and seasons from a file catalogue, and plays them via MPV as continuous channels.
Web console, web or infrared remote, on-screen branding and REST API.

## How it is wired
```mermaid
flowchart TD
  ST["station_manager.py"] --> CA["catalog.py"]
  LS["liquid_schedule.py"] --> CA
  LM["liquid_manager.py"] --> BL["liquid_blocks.py"]
  SP["station_player.py"] --> LM
  SP --> MPV["MPV"]
  WS["fs42_server.py"] --> ST
```

## Trying it
```bash
git clone https://github.com/shane-mason/FieldStation42
cd FieldStation42
bash install.sh
source env/bin/activate
python3 station_42.py
```

## Cost and gotchas
Requires Linux or WSL, Python 3.10 and MPV; you supply the videos.
The console listens on port 4242.

## What it is not
It is not an on-demand media server nor a content source.

## Alternatives
Not documented: the README names no competitor.

## For you
Skip, unless you fancy some nostalgic tinkering: no data or AI use.
