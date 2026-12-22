# awslabs/swift-aws-lambda-runtime

> **A runtime for writing and deploying AWS Lambda functions in Swift.**

## The problem
Lambda does not provide a ready-to-use Swift runtime.

## What it actually does
Implements the Lambda Runtime API with an asynchronous HTTP client on SwiftNIO.
SwiftPM plugins initialise, build and deploy the function.
`swift run` starts a local test server on port 7000.
Handles streamed responses and background tasks.

## How it is wired
```mermaid
flowchart TD
  PKG["Package.swift"] --> RT["Sources/AWSLambdaRuntime"]
  PB["Plugins/AWSLambdaBuilder"] --> H["Sources/AWSLambdaPluginHelper"]
  PD["Plugins/AWSLambdaDeployer"] --> H
  PI["Plugins/AWSLambdaInitializer"] --> H
  MS["Sources/MockServer"] --> RT
  EX["Examples"] --> RT
```

## Trying it
```bash
swift package lambda-init --allow-writing-to-package-directory
swift run &
swift package --allow-network-connections docker lambda-build
swift package --allow-network-connections all:443 lambda-deploy
```

## Cost and gotchas
Swift 6.x, Docker or Apple container, configured AWS CLI; the AWS bill is on you.
Package announced as experimental, reserved for evaluation.

## What it is not
It is not an official runtime with guaranteed stability, nor useful for Python functions.

## Alternatives
None named in the README.

## For you
Skip, since your data Lambdas will be in Python and this package is still in evaluation.
