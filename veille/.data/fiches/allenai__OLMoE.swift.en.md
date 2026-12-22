# allenai/OLMoE.swift

> **iOS application that runs the open OLMoE model offline on the device.**

## The problem
Querying a language model usually goes through a remote server, which receives the data.

## What it actually does
Downloads the model files then generates answers locally, even in airplane mode. Relies on llama.cpp and ggml. A Lambda function with device attestation serves only conversation sharing.

## How it is wired
```mermaid
flowchart TD
  VIEW["Views ContentView"] --> MODEL["OLMoE.swift/Model"]
  CONF["Configuration.swift"] --> MODEL
  FLAGS["Constants FeatureFlags"] --> VIEW
  MODEL --> LAMBDA["lambda_function.py"]
  LAMBDA --> ATT["attestation.py"]
```

## Trying it
```bash
git clone https://github.com/allenai/OLMoE.swift.git
```

## Cost and gotchas
Xcode, and a device of iPhone 15 Pro level or above. The initial model download takes up space.

## What it is not
It is not a generic inference SDK nor an Android application. The repository has not been pushed to since April 2025.

## Alternatives
- LlamaCPP: the underlying engine, preferable for integrating another model.

## For you
Watch, as it is a readable example of on-device inference of an open model, useful if you target mobile.
