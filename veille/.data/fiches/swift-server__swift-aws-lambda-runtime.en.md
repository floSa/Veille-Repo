# swift-server/swift-aws-lambda-runtime

> **A catalogue entry for the Swift runtime on AWS Lambda.**

## The problem
Running Swift on Lambda requires a runtime that talks to the AWS API.

## What it actually does
Same README as awslabs/swift-aws-lambda-runtime, which is the address used in the commands.
Asynchronous runtime on SwiftNIO and plugins to create, build and deploy.
A mock server allows local testing.

## How it is wired
```mermaid
flowchart TD
  PKG["Package.swift"] --> RT["Sources/AWSLambdaRuntime"]
  I["Plugins/AWSLambdaInitializer"] --> H["Sources/AWSLambdaPluginHelper"]
  B["Plugins/AWSLambdaBuilder"] --> H
  D["Plugins/AWSLambdaDeployer"] --> H
  M["Sources/MockServer"] --> RT
  EX["Examples"] --> RT
```

## Trying it
```bash
swift package add-dependency https://github.com/awslabs/swift-aws-lambda-runtime.git --from 3.0.0
swift package lambda-init --allow-writing-to-package-directory
swift run &
```

## Cost and gotchas
Swift 6.x, Docker, AWS CLI; AWS bill on you. Experimental status.

## What it is not
It is not a distinct project to evaluate on top of the awslabs version.

## Alternatives
- awslabs/swift-aws-lambda-runtime: address the README gives for the dependency.

## For you
Skip: duplicate of a neighbouring fiche and a language outside your data stack.
