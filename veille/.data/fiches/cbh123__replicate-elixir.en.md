# cbh123/replicate-elixir

> **Elixir client of the Replicate API** to run hosted models from your code.

## The problem
Calling Replicate's HTTP API by hand forces you to handle predictions, waiting and pagination yourself.

## What it actually does
Runs a model synchronously or in the background, with webhook, cancellation and waiting. Covers models, versions, deployments and pagination. A mock client allows testing without calling the API.

## How it is wired
```mermaid
flowchart TD
  API["lib/replicate.ex"] --> PRED["predictions.ex"]
  API --> MOD["models.ex"]
  PRED --> CLI["client.ex"]
  MOD --> CLI
  DEP["deployments.ex"] --> CLI
  CLI --> BEH["client/behaviour.ex"]
  MOCK["mock_client.ex"] --> BEH
```

## Trying it
```bash
export REPLICATE_API_TOKEN=<your token>
```
Then add `{:replicate, "~> 1.3.0"}` in `mix.exs`.

## Cost and gotchas
API usage is billed to your Replicate account. Do not write the token in the code.

## What it is not
It is not an inference engine: everything runs at Replicate. The last push dates back to March 2025.

## Alternatives
No alternative named in the README.

## For you
Skip unless you have an Elixir application: in Python, you would use Replicate's official client.
