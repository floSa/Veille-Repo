# aws/agentcore-cli

> **CLI and terminal interface to create, deploy and invoke agents on Amazon Bedrock AgentCore.**

## The problem
Calling the AgentCore APIs directly requires several services, execution roles and handling streamed responses.

## What it actually does
Creates a project described by `agentcore.json`, adds managed agents (Harness, in YAML) or your own code (Runtime), and deploys them with an AWS CDK application. Commands to invoke, view logs and traces, evaluate. JSON output for CI or a coding assistant.

## How it is wired
```mermaid
flowchart TD
  IDX["src/index.ts"] --> HAND["src/handlers"]
  HAND --> TUI["src/components"]
  HAND --> CORE["src/core"]
  CORE --> SCH["src/projectSchemas"]
  CORE --> IO["src/io"]
  SCR["scripts/build.ts"] --> IDX
```

## Trying it
```bash
npm install -g @aws/agentcore
agentcore create --name MyProject
cd MyProject
agentcore add harness --name MyAssistant
agentcore deploy
agentcore invoke --harness MyAssistant --prompt "Hey, what can you do for me?"
```

## Cost and gotchas
Node 20.12+, AWS credentials, `uv` for the Python templates. Deployed resources and model calls are billed by AWS. Uninstall the old Starter Toolkit, which uses the same command.

## What it is not
It is not a standalone agent framework or a runner outside AWS. `status` ignores resources added by hand to the CDK stack.

## Alternatives
None named as a repository in the README.

## For you
Watch, as it is the direct route to industrialize agents if your infrastructure is on AWS, but it ties you to it.
