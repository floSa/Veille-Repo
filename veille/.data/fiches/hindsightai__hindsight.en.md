# hindsightai/hindsight

> Memory server for AI agents: retain, recall and consolidate what they learn over time.

## The problem
An agent forgets everything between two sessions, and vector search alone recalls facts without drawing consolidated beliefs from them.

## What it actually does
Three operations: `retain` (an LLM extracts facts, entities, dates), `recall` (four parallel searches: semantic, keyword, graph, temporal, with reranking) and `reflect`. In the background, it consolidates facts into observations with evidence and maintains "mental models". Storage on PostgreSQL with pgvector. Python, Node, Go clients, CLI, one MCP endpoint per bank. Paid cloud option.

## How it is wired
Simplified diagram based on the sheet, no diagram supplied.
```mermaid
flowchart LR
  AG["Agent ou client"] --> API["API :8888"]
  API --> RET["retain : extraction par LLM"]
  RET --> PG["PostgreSQL pgvector"]
  API --> REC["recall : 4 stratégies"]
  PG --> REC
  PG --> OBS["Observations et modèles mentaux"]
```

## Trying it
```bash
export OPENAI_API_KEY=sk-xxx
docker run -it --pull always --name hindsight --restart unless-stopped -p 8888:8888 -p 9999:9999 \
  -e HINDSIGHT_API_LLM_API_KEY=$OPENAI_API_KEY \
  -v hindsight-data:/home/hindsight/.pg0 \
  images.hindsight.ai/hindsight:latest
pip install hindsight-client -U
```

## Cost and gotchas
Every `retain` calls an LLM: the bill is on you, unless you use a local model (ollama, lmstudio). Existing subscriptions may work. Hindsight Cloud is billed by usage. Benchmarks are published by the vendor, with third-party reproduction announced.

## What it is not
Not a simple conversation history. The README admits it is overkill for simple n8n workflows.

## Alternatives
No alternative named in the README.

## For you
Adopt for an agent project with long-term memory: simple Docker deployment, MIT, multi-language clients; measure the cost in LLM calls first.
