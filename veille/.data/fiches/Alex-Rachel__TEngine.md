---
schema: 1
depot: Alex-Rachel/TEngine
source_readme_sha: 536657629a0fd401
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: une personne
alertes: []
verdict: ignorer
---

# Alex-Rachel/TEngine

> Framework client Unity, documenté en chinois, avec mise à jour à chaud et gestion des ressources.

## Le problème
Assembler ressources, configuration, UI et correctifs à chaud pour un jeu Unity prend du temps.

## Ce que ça fait vraiment
Réunit HybridCLR (mise à jour à chaud), YooAsset (ressources, caches LRU/ARC) et Luban (tables de configuration).
Ajoute événements, pools, UI générée et chaîne de démarrage par procédures.
Fournit un workflow assisté par IA avec vérification via `workflow.py`.

## Comment c'est branché
```mermaid
flowchart TD
  LB["Tools/Luban"] --> GC["Configs/GameConfig"]
  GC --> PK["Packages"]
  GE["GameEventSourceGenerator"] --> PK
  PK --> PS["ProjectSettings"]
  PS --> BC["BuildCLI"]
  AG["AGENTS.md"] --> CX[".codex/"]
```

## Essayer
```bash
git clone https://github.com/ALEXTANGXIAO/TEngine.git
git checkout demo
python .codex/scripts/workflow.py doctor
```

## Coût et pièges
Unity 2021.3.20f1c1 recommandé (2019.4 à 2022.3 pris en charge). Documentation en chinois.

## Ce que ce n'est pas
Pas un framework serveur : client uniquement, les serveurs .NET sont seulement suggérés.

## Alternatives
- JEngine : solution de mise à jour à chaud pour Unity.
- DGame : variante construite à partir de TEngine.

## Pour toi
À ignorer : développement de jeux Unity, hors périmètre data et MLOps.

