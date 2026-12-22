# galaxyproject/galaxy

> **Web platform** for reproducible scientific analysis, mainly for researchers and bioinformaticians.

## The problem
Chaining analysis tools on the command line makes results hard to reproduce and inaccessible to non-programmers.

## What it actually does
A Vue client calls a Python API that launches tools declared in `tools/`, with their reference data. Tools are installed from the Tool Shed or added by hand, and the documentation covers server administration.

## How it is wired
```mermaid
flowchart TD
  A["client/src Vue"] --> B["lib/galaxy"]
  C["run.sh"] --> B
  B --> D["tools"]
  B --> E["tool-data"]
  F["config"] --> B
  G["lib/tool_shed"] --> B
```

## Trying it
```bash
python -V
sh run.sh
```
Then open `http://localhost:8080`.

## Cost and gotchas
Python 3.10 or later. The dependencies of all the tools are not included: install them from the administration. Vast project, 2,846 open tickets.

## What it is not
Not a general-purpose MLOps orchestrator nor a simple Python package: it is a server to operate.

## Alternatives
None cited in the README.

## For you
Keep an eye on it: a reference for the reproducibility of scientific workflows, relevant mainly in bioinformatics.
