---
schema: 1
depot: leoafarias/fvm
source_readme_sha: 446243c62bed8d5b
ecrite_le: 2026-12-22
nature: outil
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: une personne
alertes: [mainteneur unique]
verdict: ignorer
---

# leoafarias/fvm

> **Gestionnaire de versions Flutter** par projet, pour développeurs et équipes mobiles.

## Le problème
Changer de canal Flutter est lent et les membres d'une équipe finissent avec des versions divergentes.

## Ce que ça fait vraiment
Installe plusieurs SDK Flutter, en fixe un par projet et bascule sans réinstaller. Distribué via pub.dev, binaires GitHub, Homebrew, Chocolatey et Docker ; un serveur MCP expose la CLI aux agents.

## Comment c'est branché
```mermaid
flowchart TD
  main["bin/main.dart"] --> run["runner.dart"]
  run --> use["use_command.dart"]
  use --> wf["use_version.workflow.dart"]
  wf --> cache["ensure_cache.workflow.dart"]
  cache --> cs["cache_service.dart"]
  mcp["fvm_mcp server.dart"] --> main
```

## Essayer
Aucune commande d'usage dans le README ; voir le guide Getting Started.

## Coût et pièges
Gratuit. Les SDK multiples occupent du disque ; le développement du dépôt demande Dart 3.6 ou plus.

## Ce que ce n'est pas
Pas Flutter lui-même ni un outil de build. Le README détaille surtout la procédure de publication.

## Alternatives
Aucune nommée dans le README.

## Pour toi
À ignorer : utile seulement si tu développes en Flutter.

