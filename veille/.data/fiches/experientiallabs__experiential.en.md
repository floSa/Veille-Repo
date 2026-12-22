# experientiallabs/experiential

> **OpenAI-compatible LLM gateway and router** to manage agent budgets and models.

## The problem
Agents calling several providers escape control of costs, permissions and quality.

## What it actually does
Starts a local gateway serving hosted models, on your key or local ones, through a single API.
Issues keys with aliases and budgets, and controls who uses which model.
From OpenTelemetry traces, builds a simulation, evaluates and tunes a router.
Can also fine-tune an open model with Tinker.

## How it is wired
```mermaid
flowchart TD
  CLI["exp/cli/app.py"] --> GW["native/src/server.rs"]
  GW --> RT["gateway/routing.py"]
  RT --> PV["providers/transport.py"]
  TR["traces/ingest"] --> ST["project/store.py"]
  ST --> WM["world_model/application.py"]
  EV["evaluation/service.py"] --> FIT["router/fit/workflow.py"]
  FIT --> RT
```

## Trying it
```bash
pip install experiential
exp
exp build support-agent
exp optimize model support-agent
exp config telemetry disable
```

## Cost and gotchas
Provider keys and inference budget are on you. PostHog telemetry enabled by default. The hosted version requires uploading your traces.

## What it is not
Not a model: it is a layer between your agents and the providers.
Project created in June 2026, still young.

## Alternatives
No alternative named in the README.

## For you
Watch, as per-agent routing and budget meet a real MLOps need, but the project's youth calls for an isolated trial before entrusting it with traces.
