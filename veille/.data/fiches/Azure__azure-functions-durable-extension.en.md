# Azure/azure-functions-durable-extension

> **Azure Functions extension** for writing long-running, stateful workflows in code.

## The problem
Serverless functions are stateless: chaining steps, resuming after a failure or waiting for hours forces you to cobble together queues and databases.

## What it actually does
It adds three types of functions: orchestrators (long workflows), activities (units of work) and entities (explicit state). The in-process engine lives in one module, the isolated model in another, and C# analyzers check user code. Published as NuGet packages.

## How it is wired
```mermaid
flowchart TD
  WK["Worker.Extensions.DurableTask"] --> WJ["WebJobs.Extensions.DurableTask"]
  AN["Analyzers"] --> WJ
  SC["FunctionsScale"] --> WJ
  TI["TypedInterfaces"] --> WJ
  E2["test/e2e"] --> WK
  AZ["azure-pipelines.yml"] --> WJ
  SMP["samples"] --> WK
```

## Trying it
```bash
func extensions install -p Microsoft.Azure.WebJobs.Extensions.DurableTask -v <latest version on Nuget.org>
```

## Cost and gotchas
Extension under MIT, but execution goes through Azure Functions, billed according to the plan. It can run locally or on Kubernetes. Extension bundles only apply to non-.NET languages.

## What it is not
It is not an orchestrator independent of Functions, nor a data pipeline scheduler with an interface. There are 206 open issues.

## Alternatives
None cited in the README.

## For you
Worth watching if your MLOps infrastructure is on Azure: orchestrators suit long inference chains; otherwise the coupling to Functions is not worth it.
