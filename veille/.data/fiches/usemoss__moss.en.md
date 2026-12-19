# usemoss/moss

> Hosted low-latency LLM inference API with built-in retrieval, for voice and real-time agents.

## The problem
Voice agents need a very fast first token and up-to-date data, which the retrieve-then-model chain slows down.

## What it actually does
The repository contains the clients (Python, Node, Elixir, Swift), recipes and integrations (LiveKit, Pipecat, Vapi, LangChain, Vercel AI SDK), not the gateway or the models. A call to `moss/fastlane-1` can name indexes that Moss queries before the model answers. Compatible with an OpenAI client by changing the URL and the key.

## How it is wired
```mermaid
flowchart LR
  C["SDK Moss ou client OpenAI"] --> GW["Moss Inference (hébergé)"]
  GW --> IDX["Index nommés dans indexes"]
  IDX --> GW
  GW --> MOD["moss/fastlane-1"]
  MOD --> OUT["Réponse ou appels d'outils"]
```

## Trying it
```bash
export MOSS_PROJECT_ID="your-project-id"
export MOSS_PROJECT_KEY="your-project-key"
curl --fail-with-body -sS https://inference.moss.dev/v1/responses \
  -H "Authorization: Bearer ${MOSS_PROJECT_ID}:${MOSS_PROJECT_KEY}" \
  -H "Content-Type: application/json" \
  -d '{"model":"moss/fastlane-1","input":"Reply with the word ready."}'
```

## Cost and gotchas
Calls are billed against the project's credits (pricing on their site). The BSD-2 license covers only the clients, not the service. The cited CALLM ranking (first of 31, 242 ms) is a third-party benchmark measurement, not verified here.

## What it is not
Not a self-hostable engine: the gateway and the models are not in the repository.

## Alternatives
Tell-1 (Retell AI) and Claude Haiku 5.5: second and third in the cited ranking, to prefer depending on your existing provider.

## For you
Worth watching: interesting for a voice agent with a tight latency budget, at the price of a single provider and per-call billing.
