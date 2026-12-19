# google-research/harness2

> Research framework that automatically refines an agent's harness (prompts, tools, memory), for those optimizing agents.

## The problem
The harness around a model (prompts, tools, skills) is tuned by hand and does not adapt to new tasks.

## What it actually does
A "propose, probe, compose" loop: proposes harness modifications, tests them on the same task and composes a refined harness without ground truth. A second level keeps a persistent improvement harness. Eight editable components, OpenCode or Codex executors, JobBench, LAB and WorkBuddy-Bench benchmarks. Announced gains of up to 11.5 points on WorkBuddy-Bench.

## How it is wired
```mermaid
flowchart TD
  RS["cli/run_sweep.py"] --> RE["core/recursion.py"]
  RE --> PR["core/proposer.py"]
  RE --> EX["substrate/opencode.py ou codex.py"]
  EX --> BN["benchmarks/lab.py"]
  RE --> JD["core/judge.py"]
  JD --> RP["cli/report.py"]
```

## Trying it
```bash
uv venv --python 3.12 .venv
source .venv/bin/activate
uv pip install -e '.[render]'
harness2-demo --output runs/demo --k 2
```

## Cost and gotchas
The local demo requires no credentials. The benchmarks require Vertex AI and gcloud, Node.js 20+, Docker for WorkBuddy-Bench; model calls are billed. The executor's network access is not restricted: benchmark answers can be found online.

## What it is not
Not a supported Google product, nor eligible for the security bounty program. Not a ready-to-use agent: a harness optimization tool, evaluated on three benchmarks.

## Alternatives
No alternative named in the README.

## For you
Watch: interesting for agent optimization research, but costly and on Vertex AI.
