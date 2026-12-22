# xlang-ai/Spider2

> A **text-to-SQL benchmark** on real enterprise workflows, for evaluating models and agents.

## The problem
Classic text-to-SQL benchmarks use small, clean databases.
They overestimate what a model can do on a real warehouse.

## What it actually does
Three sets: Snow on Snowflake, Lite on BigQuery, Snowflake and SQLite (547 examples each), DBT on DuckDB (68 tasks).
Reference agents solve the tasks, then evaluation suites compare with the expected results.
Only part of the reference answers is public; the full score goes through the leaderboard.

## How it is wired
```mermaid
flowchart TD
  AGL["spider-agent-lite"] --> LITE["spider2-lite"]
  AGS["spider-agent-snow"] --> SNOW["spider2-snow"]
  AGD["spider-agent-dbt"] --> DBT["spider2-dbt"]
  LITE --> ELITE["spider2-lite/evaluation_suite"]
  SNOW --> ESNOW["spider2-snow/evaluation_suite"]
  GOLD["gold-tables"] --> ELITE
```

## Trying it
No command in the README: create the BigQuery and Snowflake accounts, then follow the agent folders.

## Cost and gotchas
Snow and DBT are announced as cost-free; Lite incurs BigQuery charges. Snowflake access is requested through a form.
The evaluated model is at your expense. Do not fine-tune a model on the reference SQL.

## What it is not
It is not a text-to-SQL engine to put into service.
It cannot be run offline in its full version.

## Alternatives
None offered as a replacement in the README.

## For you
Keep an eye on it if you evaluate SQL agents, since it tests databases and dialects close to enterprise reality.
