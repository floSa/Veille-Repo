# aws/aws-sdk-net

> **Official AWS SDK** to call Amazon services from .NET applications.

## The problem
Calling AWS APIs by hand imposes signing, serialization and error handling for each service.

## What it actually does
Publishes one NuGet package per service around a common core.
Generates the code from the service models.
Ships analyzers that flag invalid values.
In V4, collections are `null` by default.

## How it is wired
```mermaid
flowchart TD
  mod["generator/ServiceModels"] --> src["sdk/src"]
  smi["generator/SmithyDotNet"] --> src
  ana["sdk/code-analysis"] --> src
  test["sdk/test"] --> src
  bt["buildtools/CustomTasks"] --> src
  src --> doc["docgenerator"]
```

## Trying it
```bash
dotnet test AWSSDK.ProtocolTests.NetStandard.csproj
```

## Cost and gotchas
AWS services are billed. Integration tests create resources: never on a production account.
Some features require the CRT package; V4 can cause null references.

## What it is not
Not a Python SDK.
Not a local emulator of AWS services.

## Alternatives
None cited in the README.

## For you
Skip: in data and MLOps with Python, this .NET SDK is only useful in a C# project.
