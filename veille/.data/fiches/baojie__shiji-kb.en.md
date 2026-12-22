# baojie/shiji-kb

> Knowledge graph of the Chinese Records of the Grand Historian, built by LLM agents, with its method.

## The problem
An ancient text of 577,000 characters allows neither cross-checking nor querying. Manual annotation would take months.

## What it actually does
It publishes annotated entities, events and relations, an online reader, timelines and an agent-maintained wiki. The method lives in SKILL files executed by the AI, with reflection cycles that fix errors. Convergence measurements are reported by the author.

## How it is wired
```mermaid
flowchart TD
  T["Texte du Shiji"] --> A["kg/entities"]
  A --> E["kg/events"]
  E --> R["kg/relations"]
  A --> H["render_shiji_html.py"]
  E --> W["wiki/scripts"]
  S["wiki/server/serve.py"] --> W
```

## Trying it
```bash
git clone https://github.com/baojie/shiji-kb.git
cd shiji-kb
pip install -r requirements.txt
python generate_all_chapters.py
python3 wiki/server/serve.py wiki/public 8000
```

## Cost and gotchas
Reading is free; rebuilding the pipeline consumes LLM tokens. The README announces CC BY-NC-SA for the data, not detected by GitHub.

## What it is not
It is not a validated historical source: the author acknowledges annotation and relation errors. The content is in Chinese.

## Alternatives
None named in the README.

## For you
Worth watching: the annotation, checking, reflection loop is a concrete case to transpose to your own corpora.
