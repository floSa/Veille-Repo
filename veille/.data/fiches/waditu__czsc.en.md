# waditu/czsc

> **Technical analysis library** based on Chan theory, with a Rust core and a Python interface.

## The problem
Identifying the fractals, segments and pivots of this theory by hand is slow and subjective.

## What it actually does
Detects fractals, "bi" and pivot zones on candlesticks.
More than 220 signal functions, with signal, event and position logic.
Weight-based backtesting via `wbt` and HTML charts.
Tushare, TQSdk and CCXT connectors.

## How it is wired
```mermaid
flowchart TD
  CORE["czsc-core"] --> PY["czsc-python"]
  SIG["czsc-signals"] --> PY
  TR["czsc-trader"] --> PY
  PY --> INIT["czsc/__init__.py"]
  CONN["czsc/connectors"] --> INIT
  UT["czsc/utils"] --> INIT
```

## Trying it
```bash
pip install czsc -U
uv pip install czsc
```

## Cost and gotchas
Free library; the data sources may require an account or a token. Python 3.10 minimum; Rust and maturin to build. 1.0 is incompatible with 0.9.

## What it is not
It is not a guaranteed-profit system: the README does not validate the theory.
Documentation mostly in Chinese.

## Alternatives
None named in the README.

## For you
Watch for the Rust and PyO3 architecture; the trading method remains to be validated before any use.
