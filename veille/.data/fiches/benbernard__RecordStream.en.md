# benbernard/RecordStream

> **Composable commands to create, transform and display streams of JSON records.**

## The problem
Filtering and aggregating logs or CSV on the command line forces you to stack awk, sed and jq.

## What it actually does
More than 40 `recs` commands chained by pipes: reading from CSV, database, processes or XML, filter, sort, join, aggregation, output as table or CSV. Rewritten in TypeScript with Bun; the old Perl version is kept.

## How it is wired
```mermaid
flowchart TD
  BIN["bin/recs.ts"] --> DSP["src/cli/"]
  DSP --> OPS["src/operations/"]
  OPS --> AGG["src/aggregators/"]
  OPS --> SNP["src/snippets/"]
  OPS --> CLP["src/clumpers/"]
  TST["tests/"] --> OPS
```

## Trying it
```bash
curl -fsSL https://raw.githubusercontent.com/benbernard/RecordStream/master/install.sh | bash
recs fromcsv --header purchases.csv \
  | recs collate --key customer -a sum,amount \
  | recs totable
```

## Cost and gotchas
Free. Installation goes through a remote script to review first; the binary checks for updates every day, which can be disabled with `--no-update-check`.

## What it is not
It is not a big data engine or an orchestrator. The executed code snippets must not come from an untrusted source.

## Alternatives
None named in the README.

## For you
Watch, as it is handy for exploring JSON Lines in the terminal, but DuckDB or pandas already cover the essentials.
