# HiveForensics-AI/knolo-core

> Open framework to package agent knowledge into verifiable images, pinned by fingerprint.

## The problem
The context given to agents is opaque and not reproducible: you cannot tell which evidence was used for an answer, nor replay it.

## What it actually does
Knolo wraps sources, passages and claims into a "Knowledge Image" with SHA-256 roots, verifiable and migratable from V4. The KAR engine evaluates the smallest set of evidence for a proposition, with a replayable receipt. No model is called: the host provides it. The CLI can search, install and publish packages on a Hub.

## How it is wired
```mermaid
flowchart TD
    A["Sources et affirmations"] --> B["Image de connaissance V5"]
    B --> C["Vérifier"]
    B --> D["Requête déterministe"]
    B --> E["Source CEG puis graphe de preuves"]
    E --> F["KAR : ensemble minimal de preuves"]
    D --> G["Agents, produits, Studio"]
    F --> G
```

## Trying it
```bash
npx create-knolo-app my-knowledge-app
npm install -g @knolo/cli
knolo search "refund policy"
claude mcp add knolo -- npx -y @knolo/mcp@0.2.5 --config /absolute/knolo-mcp.json
```

## Cost and gotchas
Free. Node is required; `knolo ask` needs a model that you provide (Ollama by default or an OpenAI-compatible endpoint). 1,083 open issues. README truncated: the detail of the end was not read.

## What it is not
"Verified" does not mean "true": it is an integrity check. Domain packages (contracts, policy, operations) still need human review before they can be trusted.

## Alternatives
No alternative named in the README (LangChain and LlamaIndex adapters are provided).

## For you
To watch: evidence traceability is relevant for audited RAG pipelines, but the surface is large and young, with a high ticket load.
