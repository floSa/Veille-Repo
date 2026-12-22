# open-knowledge-format/open-knowledge-format

> **Markdown format with YAML front matter for describing knowledge readable by humans and agents.**

## The problem
Data catalogue metadata is locked in proprietary services, poorly readable by an agent.

## What it actually does
Specifies (v0.3) folders of Markdown files with provenance, verification, freshness and attested computations.
Provides a reference agent that produces these folders from BigQuery and the web.
Generates a standalone HTML graph page, and two skills for code agents.

## How it is wired
```mermaid
flowchart TD
  e["sources/bigquery.py"] --> d["agent.py"]
  g["tools/web_tools.py"] --> d
  d --> f["bundle/synthesizer.py"]
  f --> h["bundles/ga4"]
  a["SPEC.md"] --> b["okf-generate/scripts/validate.py"]
  h --> k["viewer/generator.py"]
```

## Trying it
```bash
python3.13 -m venv .venv
.venv/bin/pip install --index-url https://pypi.org/simple/ -e .[dev]
.venv/bin/python -m reference_agent visualize --bundle ./bundles/<name>
```

## Cost and gotchas
The reference agent requires Gemini (key or Vertex AI) and a Google Cloud project: the BigQuery bytes read are billed to you. The format alone costs nothing.

## What it is not
It is not a data catalogue or a query engine. The agent is a proof of concept; the specification is still at 0.x.

## Alternatives
- Apache Ossie: semantic model, complementary according to the usage guide provided.

## For you
Watch and try on a small scale: documenting tables for agents is a real data need, but the format is young.
