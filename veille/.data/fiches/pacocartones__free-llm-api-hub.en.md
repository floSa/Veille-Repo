# pacocartones/free-llm-api-hub

> Verified, dated dataset of free model APIs: offers, quotas, pitfalls.

## The problem
Lists of free LLM APIs age quickly: quotas change and "free" offers become paid without warning.

## What it actually does
A schema-validated `data/providers.json` file describes 95 providers (text, voice, embeddings, reranking, OCR, image). Each row has a verification date and a link to the official docs. The README ranks a top by score, collections by constraint (no card, no phone, commercial) and a "notably not free" list. A widget, a static JSON API and an MCP server are provided.

## How it is wired
```mermaid
flowchart LR
    A["data/providers.json"] --> B["Validation par schéma en CI"]
    A --> C["README généré"]
    A --> D["API JSON statique"]
    A --> E["Serveur MCP npm"]
    A --> F["Site freellmapihub.com : dépôt privé"]
```

## Trying it
```bash
curl -s https://raw.githubusercontent.com/pacocartones/free-llm-api-hub/main/data/providers.json \
  | jq -r '.providers[]
      | select(.category=="ongoing" and .card_required==false and .phone_required==false)
      | .name'
```

## Cost and gotchas
Free. It is community-run and not affiliated with the providers: terms change without notice, so check with them. The site is in a private repository. Updates are partly AI-assisted, which the repository declares.

## What it is not
Not a proxy nor a guarantee: it provides no access to the models, only references. "Verified" has limits, detailed in the methodology.

## Alternatives
No alternative named in the README.

## For you
Adopt: excellent for choosing a free API to prototype with, with dates, sources and pitfalls, under the MIT license and machine-readable.
