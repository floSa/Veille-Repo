# man-group/ArcticDB

> Serverless DataFrame database for Python, stored on S3 or LMDB, designed for time series.

## The problem
Storing and querying very large pandas DataFrames (billions of rows) without setting up a database server.

## What it actually does
Reads and writes pandas DataFrames, NumPy arrays and native types to S3, LMDB or Azure Blob, through a C++ engine. Versions the data (time travel, snapshots), accepts a free-form schema and filters or aggregates with a pandas-like syntax. Each symbol is independent.

## How it is wired
Simplified diagram based on the sheet, no diagram provided.
```mermaid
flowchart LR
  A["Pandas / NumPy"] --> B["API Python arcticdb"]
  B --> C["Moteur C++ (compression)"]
  C --> D["S3"]
  C --> E["LMDB"]
  C --> F["Azure Blob"]
```

## Trying it
```bash
pip install arcticdb
# ou
conda install -c conda-forge arcticdb
```
```python
import arcticdb as adb
ac = adb.Arctic("lmdb:///<path>")
ac.create_library('travel_data')
lib = ac['travel_data']
lib.write("my_data", df)
data = lib.read("my_data")
```

## Cost and gotchas
The README says that production use, commercial use or use as a database service requires a paid licence from ArcticDB Limited. Licence not identified by GitHub: read it before any use. 394 open issues.

## What it is not
Not a server: everything is client-side. Not a general-purpose SQL database. The engine is free to test, not for production.

## Alternatives
No alternative named in the README.

## For you
Worth watching: a very good fit for pandas time series, but the paid production licence means you must settle things with the vendor before building on it.
