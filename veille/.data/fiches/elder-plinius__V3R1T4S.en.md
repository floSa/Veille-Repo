# elder-plinius/V3R1T4S

> Kit and catalog of open problems handed to a coding agent, with verification of results.

## The problem
Agent tokens go unused, and a result "discovered" by a model is easy to overrate.

## What it actually does
You paste one line to an agent: it asks six questions, then tackles one problem out of 287 spread across 18 categories.
Every result must pass a null test, three skeptical reviewers and `check_run.py` before publication.
The repository announces 53 results, most of them verified only internally.

## How it is wired
```mermaid
flowchart TD
  AG["AGENTS.md"] --> KIT["kit/"]
  KIT --> BANK["bank/"]
  BANK --> KU["known-unknowns/"]
  KU --> KK["known-knowns/"]
  KK --> TROPHY["TROPHY_CASE.md"]
  KK --> SITE["site/build.py"]
```

## Trying it
```bash
cc -O3 -o ddcheck known-knowns/biggest-graphs/verify-it-yourself/ddcheck.c -lpthread
./ddcheck known-knowns/biggest-graphs/graphs/G_15_4_n13365.edges 15 4 4
```

## Cost and gotchas
Runs consume your plan, your API credits and your compute. The agent executes code on your machine: watch permissions and scheduling.

## What it is not
It is not a community-validated result: most nights find nothing, and several wins are not recorded by the keepers of the tables.

## Alternatives
No alternative named in the README.

## For you
Worth watching for the verification protocol (decoys, independent reviewers, mechanical check), transferable to your agent evaluations, with caution about the claims.
