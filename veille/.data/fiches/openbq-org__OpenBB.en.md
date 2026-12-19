# openbq-org/OpenBB

> Financial data integration layer: one Python, one workspace, REST APIs and MCP servers.

## The problem
Market data comes from proprietary, licensed or public sources, each with its own interface. Connecting them to notebooks, spreadsheets and AI agents requires repeated glue code.

## What it actually does
The `openbb` package gives unified access, for example `obb.equity.price.historical("AAPL")` then `to_dataframe()`. The `openbb-api` command launches a local FastAPI server on port 6900, which you connect to OpenBB Workspace. A separate CLI (`openbb-cli`) exists. Stated principle: connect once, consume everywhere (Python, Excel, MCP, REST).

## How it is wired
Simplified diagram based on the sheet, no diagram provided.
```mermaid
flowchart LR
  S["Sources de données"] --> ODP["Paquet openbb"]
  ODP --> PY["Python et DataFrame"]
  ODP --> API["openbb-api FastAPI :6900"]
  API --> WS["OpenBB Workspace"]
  ODP --> MCP["Serveurs MCP"]
```

## Trying it
```bash
pip install openbb
openbb-api
pip install openbb-cli
```
```python
from openbb import obb
output = obb.equity.price.historical("AAPL")
df = output.to_dataframe()
```

## Cost and gotchas
The library is free. Python 3.11 to 3.14. Some data sources require their own keys. The Workspace is a separate interface, with an account. The catalog does not recognize the license: to be verified.

## What it is not
Not financial advice: the README specifies that the data is not necessarily accurate. The Workspace is not in the repository.

## Alternatives
No alternative named in the README.

## For you
Adopt for a data profile that touches finance: a single Python API avoids writing each connector. Check the license before commercial use.
