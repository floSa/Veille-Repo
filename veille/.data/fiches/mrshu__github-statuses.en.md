# mrshu/github-statuses

> Reconstructed historical GitHub status page, to track availability and incidents per service.

## The problem
The official status page does not give a clear historical view of the availability rate.

## What it actually does
Extracts incidents from the Atom feed into JSONL and CSV, with timelines and downtime windows.
Fills in missing components with GLiNER2 (precision 0.950, recall 0.883 on 447 incidents).
A static site displays the results, updated by GitHub Actions.

## How it is wired
```mermaid
flowchart TD
  ATOM["github-status-history.atom"] --> EXT["extract_incidents.py"]
  EXT --> INC["parsed/incidents.jsonl"]
  EXT --> SEG["parsed/segments.csv"]
  EXT --> DWN["parsed/downtime_windows.csv"]
  INC --> APP["site/app.js"]
  APP --> HTML["site/index.html"]
```

## Trying it
```bash
uv venv --python 3.13
uv sync
uv run python scripts/extract_incidents.py --out out
python -m http.server 8000
```

## Cost and gotchas
Python 3.11 to 3.13 only, because of `onnxruntime`. Viewing the site requires no dependency.

## What it is not
It is neither an official source nor a direct measurement: everything derives from incident announcements. Recall is low on the Issues category (0.286).

## Alternatives
No alternative named in the README.

## For you
Watch: a good example of a light pipeline combining rules and model-based extraction, with a quantified evaluation.
