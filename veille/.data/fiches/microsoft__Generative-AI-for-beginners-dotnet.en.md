# microsoft/Generative-AI-for-beginners-dotnet

> Hands-on generative AI course in five lessons with runnable examples, for .NET developers.

## The problem
Generative AI tutorials mostly target Python.
A .NET developer lacks complete examples.

## What it actually does
Five lessons cover the basics, chat and embeddings, RAG, agents and responsible AI.
The examples run with Ollama locally or with Azure OpenAI and Foundry.
Scripts deploy and then delete the Azure resources.

## How it is wired
```mermaid
flowchart TD
  l1["01-IntroductionToGenerativeAI"] --> l3["03-AIPatternsAndApplications"]
  l3 --> l4["04-AgentsWithMAF"]
  l3 --> core["samples/CoreSamples"]
  l4 --> maf["samples/MAF"]
  infra["infra/main.bicep"] --> core
  dev[".devcontainer"] --> core
```

## Trying it
```bash
ollama pull phi4-mini
dotnet run .\samples\CoreSamples\BasicChat-03Ollama\app.cs
```

## Cost and gotchas
.NET 10 required; the Ollama path needs no key or Azure account, the Azure path is billed as long as the resources exist.

## What it is not
Not a library nor an in-depth theory course.
Some announced videos are unavailable.

## Alternatives
- Generative AI for Beginners: the course cited for going deeper into theory.

## For you
Ignore if you work in Python: the concepts are known and the interest is mostly specific to .NET.
