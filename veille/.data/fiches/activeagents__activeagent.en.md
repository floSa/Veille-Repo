# activeagents/activeagent

> **AI agent framework** for Ruby on Rails, where an agent is programmed like a controller.

## The problem
Rails has no convention for model calls: prompts, tools and traces get scattered.

## What it actually does
Agents with actions using ERB templates, tools, structured output and streaming through ActionCable.
OpenAI, Anthropic, Ollama, DeepSeek, RubyLLM and other providers; delegation to sub-agents with budgets.
Separate `actionagent` gem: traces, costs, evaluations, pass threshold in CI.

## How it is wired
```mermaid
flowchart TD
  GEN["lib/generators"] --> BASE["lib/active_agent/base.rb"]
  BASE --> PROV["providers"]
  CLI["exe/activeagent"] --> PROV
  PROV --> DASH["actionagent/app"]
  PROV --> SIDE["browser-sidecar"]
```

## Trying it
```bash
bundle add activeagent
bundle add anthropic
rails generate active_agent:install
rails generate active_agent:agent TravelAgent search book confirm
```

## Cost and gotchas
The provider key is at your expense, Rails required (Ollama avoids the key). The hosted platform is paid after a limited trial. Telemetry is enabled in the configuration.

## What it is not
Not a Python library nor a ready-to-use agent.
The dashboard is not included in the base gem.

## Alternatives
- RubyLLM: unified API for more than 15 providers, usable here as a provider.

## For you
Watch it for its CI evaluations and sub-agent budgets, but pointless to adopt outside a Rails application.
