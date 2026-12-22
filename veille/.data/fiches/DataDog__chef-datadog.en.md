# DataDog/chef-datadog

> **Chef cookbook** that installs and configures the Datadog agent on Linux and Windows.

## The problem
Deploying a monitoring agent by hand across a fleet drifts quickly.
Each integration requires its own configuration file.

## What it actually does
The `dd-agent` recipe installs the agent (v7 by default, v6 and v5 possible) and renders `datadog.yaml`.
Recipes and the `datadog_monitor` resource enable the integrations.
The `datadog_integration` resource pins the version of an integration.
`system-probe` configures network and service monitoring.

## How it is wired
```mermaid
flowchart TD
AD["attributes/default.rb"] --> DA["recipes/dd-agent.rb"]
DA --> IL["recipes/_install-linux.rb"]
DA --> IW["recipes/_install-windows.rb"]
DA --> DY["datadog.yaml.erb"]
MO["recipes/mongo.rb"] --> RI["resources/integration.rb"]
SP["spec/dd-agent_spec.rb"] --> DA
```

## Trying it
```bash
knife cookbook site install datadog
berks upload
```

## Cost and gotchas
Usage-billed Datadog account, API and application keys, Chef server (client 12.7 minimum).
Keys set as attributes are stored in plain text on the Chef server; prefer `run_state`.

## What it is not
Not the agent itself nor a standalone monitoring tool.
Without Chef, it is useless.

## Alternatives
None named in the README.

## For you
Skip unless you have a Chef-managed fleet with Datadog, both being strict prerequisites.
