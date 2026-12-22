# harbor-framework/terminal-bench-2

> **Terminal task benchmark** to evaluate agents and language models in containers.

## The problem
Judging an agent on a few manual trials says nothing reliable. You need realistic, isolated, automatically verifiable tasks.

## What it actually does
Each task is a folder with instructions, metadata, a Docker image, a reference solution and tests. Harbor downloads them and runs them in parallel with the chosen agent. Tasks range from async debugging to fixing vulnerabilities.

## How it is wired
```mermaid
flowchart TD
  toml["task.toml"] --> instr["instruction.md"]
  toml --> env["environment/Dockerfile"]
  env --> sol["solution/solve.sh"]
  env --> test["tests/test.sh"]
  test --> py["tests/test_outputs.py"]
```

## Trying it
```bash
uv tool install harbor
uv run harbor run --dataset terminal-bench@2.0 \
   --agent oracle \
   --n-concurrent 4
```

## Cost and gotchas
Docker is required. With a real agent, you need an API key and the token cost of a full set is on you; measure it on one task first.

## What it is not
It is not the execution harness: that is separate, under the name Harbor. A good score does not prove success on your own code.

## Alternatives
laude-institute/terminal-bench: the old version, with its original harness.

## For you
Adopt to compare command-line agents or models: tasks verified by tests and reproducible execution.
