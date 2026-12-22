---
schema: 1
depot: mattt/AnyLanguageModel
source_readme_sha: d55157fc6595cd41
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: autre
prerequis: [aucun]
cout: clé d'API à ta charge
maturite: utilisable
gouvernance: une personne
alertes: []
verdict: surveiller
---

# mattt/AnyLanguageModel

> **Remplaçant Swift** de Foundation Models d'Apple, ouvert à des modèles locaux ou distants.

## Le problème
Le framework d'Apple ne pilote que ses modèles : changer de fournisseur oblige à réécrire le code.

## Ce que ça fait vraiment
On change l'import et on garde la même API : sessions, outils, sorties typées avec `@Generable`, images. Les fournisseurs vont d'Apple, Core ML, MLX et llama.cpp à Ollama, OpenAI, Anthropic et Gemini. Les moteurs lourds s'activent par des traits de paquet. L'usage de jetons est rapporté.

## Comment c'est branché
```mermaid
flowchart TD
  LS["LanguageModelSession.swift"] --> LM["LanguageModel.swift"]
  LS --> TL["Tool.swift"]
  LM --> AN["AnthropicLanguageModel.swift"]
  LM --> OL["OllamaLanguageModel.swift"]
  LM --> LO["MLX, CoreML, Llama"]
  AN --> TR["Shared/Transport.swift"]
  MC["AnyLanguageModelMacros"] --> GN["Generable.swift"]
```

## Essayer
Dans `Package.swift`, pas de commande à lancer :
```bash
.package(url: "https://github.com/huggingface/AnyLanguageModel", from: "0.13.0")
```

## Coût et pièges
Swift 6.1 ou plus. Les fournisseurs cloud demandent vos clés, à ne jamais intégrer dans l'application. Un bug de SwiftPM peut faire échouer la résolution avec des traits.

## Ce que ce n'est pas
Pas un moteur d'inférence : il délègue à d'autres bibliothèques. LiteRT-LM a été retiré en 0.11.0. Des bugs Xcode 26 touchent les cibles anciennes.

## Alternatives
Aucune citée dans le README comme concurrente.

## Pour toi
À surveiller si vous faites de l'IA embarquée sur Apple, car il permet de comparer modèles locaux et API sans réécrire le code.

