# wiredtiger/wiredtiger

> An embeddable key-value **storage engine**, for database developers.

## The problem
Writing B-tree, compression and connection management yourself is long and risky.

## What it actually does
According to the architecture: on-disk B-trees, connection management and `wt` tools.
Extensions add compression and encryption, with a Python binding.
Test suites and performance benchmarks come with the code. The README announces version 12.0.0.

## How it is wired
```mermaid
flowchart TD
  INC["src/include"] --> CONN["src/conn"]
  CONN --> BT["src/btree"]
  COMP["ext/compressors"] --> BT
  ENC["ext/encryptors"] --> BT
  PYL["lang/python"] --> INC
  BENCH["bench/wtperf"] --> CONN
```

## Trying it
No command documented in the README; packages and documentation are at source.wiredtiger.com.

## Cost and gotchas
Free, license to be read on the site. Bugs are reported in MongoDB's JIRA, not on GitHub.

## What it is not
Not a database server with SQL queries.
The README documents neither usage nor the API.

## Alternatives
None named in the README.

## For you
Worth following if you want to understand a database's storage layers; for a data project, use a complete database.
