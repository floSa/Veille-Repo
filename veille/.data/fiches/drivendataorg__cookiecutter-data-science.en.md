# drivendataorg/cookiecutter-data-science

> **Data science project structure generator**, for sharing reproducible work.

## The problem
Every project invents its own organization: data, notebooks and code get mixed up and are hard to review.

## What it actually does
The `ccds` command asks questions then generates `data/` (raw, interim, processed), `notebooks/`, `models/`, `reports/` and a module with `dataset.py`, `features.py`, `train.py`, `predict.py`.
Adds a Makefile, `pyproject.toml` and mkdocs documentation.

## How it is wired
```mermaid
flowchart TD
  MAIN["ccds/__main__.py"] --> CJ["ccds.json"]
  CJ --> PRE["hooks/pre_prompt.py"]
  PRE --> POST["hooks/post_gen_project.py"]
  POST --> DATA["data/"]
  POST --> MOD["modeling/"]
  TEST["tests/test_creation.py"] --> MAIN
```

## Trying it
```bash
pipx install cookiecutter-data-science
ccds
```

## Cost and gotchas
Free, Python 3.9+. v2 replaces the `cookiecutter` command with `ccds`.
The old template remains available with `-c v1`.

## What it is not
It is neither a pipeline orchestrator nor a data versioning tool.
It sets up the structure; the discipline is still up to you.

## Alternatives
No alternative named in the README.

## For you
Adopt it: a shared template with no runtime dependency, which makes your data projects easier to take over.
