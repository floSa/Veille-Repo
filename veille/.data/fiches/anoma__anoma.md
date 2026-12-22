---
schema: 1
depot: anoma/anoma
source_readme_sha: 6f9626913ae1b275
ecrite_le: 2026-12-22
nature: service
deploiement: compilation
prerequis: [aucun]
cout: gratuit
maturite: expérimental
gouvernance: entreprise
alertes: []
verdict: ignorer
---

# anoma/anoma

> **Implémentation** en Elixir du protocole Anoma, un nœud décrit par des spécifications publiques.

## Le problème
Un protocole décrit sur papier n'est utilisable qu'avec un nœud qui l'exécute.

## Ce que ça fait vraiment
Le dépôt fournit un nœud Anoma : un superviseur lance `lib/node.ex` et ses modules.
Des exemples et des tests accompagnent le code.
On le lance depuis une version précompilée, depuis les sources ou dans un conteneur Docker.
La documentation utilisateur et développeur est annoncée mais pas encore disponible.

## Comment c'est branché
```mermaid
flowchart TD
  M["mix.exs"] --> S["lib/supervisor.ex"]
  C["config/runtime.exs"] --> S
  S --> N["lib/node.ex"]
  N --> D["lib/node"]
  E["lib/examples"] --> D
  T["test"] --> D
```

## Essayer
```bash
mix deps.get
mix compile
iex -S mix
mix run --no-halt
```

## Coût et pièges
Elixir, Rust, Protobuf et le greffon `protoc-gen-elixir` en version 0.11.0 sont requis pour compiler.
Des problèmes connus touchent les dépendances `enacl` et `cairo`.

## Ce que ce n'est pas
Pas un produit documenté pour l'utilisateur final.
Le README ne décrit pas les usages du protocole et renvoie aux spécifications.

## Alternatives
Aucune nommée dans le README.

## Pour toi
Projet de protocole décentralisé sans lien avec un travail data ou IA : à ignorer sauf intérêt précis pour Elixir ou Anoma.

