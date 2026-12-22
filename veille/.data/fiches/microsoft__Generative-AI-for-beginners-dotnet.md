---
schema: 1
depot: microsoft/Generative-AI-for-beginners-dotnet
source_readme_sha: e9fec27be65b4d8e
ecrite_le: 2026-12-22
nature: doc
deploiement: rien à installer
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: entreprise
alertes: []
verdict: ignorer
---

# microsoft/Generative-AI-for-beginners-dotnet

> Cours pratique d'IA générative en cinq leçons avec exemples exécutables, pour développeurs .NET.

## Le problème
Les tutoriels d'IA générative visent surtout Python.
Un développeur .NET manque d'exemples complets.

## Ce que ça fait vraiment
Cinq leçons couvrent les bases, la conversation et les embeddings, le RAG, les agents et l'IA responsable.
Les exemples tournent avec Ollama en local ou avec Azure OpenAI et Foundry.
Des scripts déploient puis suppriment les ressources Azure.

## Comment c'est branché
```mermaid
flowchart TD
  l1["01-IntroductionToGenerativeAI"] --> l3["03-AIPatternsAndApplications"]
  l3 --> l4["04-AgentsWithMAF"]
  l3 --> core["samples/CoreSamples"]
  l4 --> maf["samples/MAF"]
  infra["infra/main.bicep"] --> core
  dev[".devcontainer"] --> core
```

## Essayer
```bash
ollama pull phi4-mini
dotnet run .\samples\CoreSamples\BasicChat-03Ollama\app.cs
```

## Coût et pièges
.NET 10 requis ; la voie Ollama est sans clé ni compte Azure, la voie Azure est facturée tant que les ressources existent.

## Ce que ce n'est pas
Pas une bibliothèque ni un cours théorique approfondi.
Certaines vidéos annoncées sont indisponibles.

## Alternatives
- Generative AI for Beginners : le cours cité pour approfondir la théorie.

## Pour toi
À ignorer si tu travailles en Python : les concepts sont connus et l'intérêt est surtout propre à .NET.

