# grafana/agento11y

> Grafana SDKs and plug-ins to observe the agents you build and your coding agents.

## The problem
Without telemetry, you cannot track agent cost, tokens, tools and drift, nor replay a conversation.

## What it actually does
Provides SDKs (Go, Python, JS, .NET, Java) and adapters (OpenAI, Anthropic, Gemini, LangChain, LlamaIndex and others) that send generations, tools and traces to Grafana Agent Observability. An `agento11y` launcher also captures sessions from Claude Code, Codex, Copilot CLI and others. Guardrails can refuse or redact a request before the model call.

## How it is wired
```mermaid
flowchart LR
    A["Application ou agent de code"] --> B["SDK agento11y"]
    B --> C["Export de générations"]
    B --> D["Traces et métriques OTel"]
    C --> E["Grafana Cloud : Agent Observability"]
    D --> E
```
Simplified diagram based on the sheet, no diagram supplied.

## Trying it
```sh
curl -fsSL https://raw.githubusercontent.com/grafana/agento11y/main/plugins/agento11y/scripts/install.sh | sh
agento11y login
agento11y codex
```

## Cost and gotchas
You need a Grafana Cloud stack and a token with write scopes. By default the SDKs send full messages (without tool content); the coding-agent plug-ins send only metadata. 171 open issues.

## What it is not
Not an agent framework nor a standalone evaluation tool: it is the client side of a hosted service. Hermes requires a separate Python plug-in.

## Alternatives
No alternative named in the README (the direct OpenTelemetry route is described there).

## For you
Adopt: if you run agents in production, this is an established way to see cost, tools and regressions, backed by an active company.
