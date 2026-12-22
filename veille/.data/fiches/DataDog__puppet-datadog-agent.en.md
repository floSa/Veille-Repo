# DataDog/puppet-datadog-agent

> **Puppet module** that installs and configures the Datadog agent on Linux and Windows.

## The problem
Deploying and configuring the agent by hand across a fleet of machines is repetitive.

## What it actually does
`init.pp` picks the platform manifest, manages the service and generates the integration configuration from templates. It can pin integrations and send Puppet reports to Datadog.

## How it is wired
```mermaid
flowchart TD
  PAR["params.pp"] --> INIT["init.pp"]
  INIT --> UBU["ubuntu.pp"]
  INIT --> WIN["windows.pp"]
  INIT --> SVC["service.pp"]
  MYSQL["integrations/mysql.pp"] --> TPL["mysql.yaml.erb"]
  INIT --> REP["reports.pp"]
  REP --> RB["datadog_reports.rb"]
```

## Trying it
```shell
puppet apply --modulepath <path_to_modules> <path_to_site.pp>
```
After adding the `datadog_agent` class with `api_key` to the manifest.

## Cost and gotchas
Puppet 7.34+ and a paid Datadog account with an API key. Module v4 drops Puppet 6 and Agent v5.

## What it is not
It is not the agent nor a standalone monitoring tool.

## Alternatives
No alternative named in the README.

## For you
Skip unless you have a fleet managed by Puppet and monitored by Datadog: for model clusters, other installation paths often apply.
