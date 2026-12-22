---
schema: 1
depot: genkit-ai/genkit-dart
source_readme_sha: 2308ecfe131c1d3d
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: autre
prerequis: [clé d'API]
cout: clé d'API à ta charge
maturite: utilisable
gouvernance: entreprise
alertes: [licence non déclarée]
verdict: surveiller
---

# genkit-ai/genkit-dart

> **SDK d'IA en Dart pour génération, outils et agents, destiné aux développeurs Dart et Flutter.**

## Le problème
Les applications Dart manquent d'une interface unique vers les fournisseurs de modèles.

## Ce que ça fait vraiment
`genkit` fournit flows, prompts, sortie structurée, outils et agents.
Des plugins branchent Google, Vertex, Anthropic, OpenAI, Chrome et MCP.
Traces OpenTelemetry et service HTTP via Shelf.

## Comment c'est branché
```mermaid
flowchart TD
  O["genkit_openai"] --> G["packages/genkit"]
  GG["genkit_google_genai"] --> G
  MC["genkit_mcp"] --> G
  AG["testapps/agents"] --> G
  ME["melos.yaml"] --> G
  T["check_plugin_exports.dart"] --> O
```

## Essayer
```bash
npx skills add genkit-ai/skills --skill developing-genkit-dart
```
Cette commande installe une aide pour agent de code, pas le SDK.

## Coût et pièges
Appels aux fournisseurs facturés sur tes clés.
Les paquets 0.x et les API expérimentales peuvent changer en version mineure ; aucune licence déclarée au catalogue.

## Ce que ce n'est pas
Pas un fournisseur de modèles.
Pas pour Python : des compétences JS, Go et Python sont dans un autre dépôt.

## Alternatives
- genkit-ai/skills : couvre Genkit en JS/TS, Go et Python.

## Pour toi
Surveiller seulement si tu intègres de l'IA dans une application Flutter, et après avoir vérifié la licence.

