---
schema: 1
depot: danger/swift
source_readme_sha: 789e8f93de4708d3
ecrite_le: 2026-12-22
nature: outil
deploiement: autre
prerequis: [Node, service tiers]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: [mainteneur unique]
verdict: ignorer
---

# danger/swift

> Version Swift de Danger, pour automatiser en CI les règles de revue des pull requests.

## Le problème
Les mêmes remarques reviennent en revue (changelog oublié, convention non suivie) et mobilisent les relecteurs. Il faut les vérifier automatiquement.

## Ce que ça fait vraiment
Tu écris un Dangerfile en Swift, typé, qui lit les fichiers modifiés et les métadonnées de la PR. Il publie messages, avertissements ou échecs sur la PR. Des plugins partagent des règles entre dépôts. Le lanceur s'appuie sur danger-js, à installer à côté.

## Comment c'est branché
```mermaid
flowchart TD
  RM["Runner/main.swift"] --> RUN["Commands/Runner.swift"]
  RUN --> CLI["CliArgsParser.swift"]
  RUN --> GEN["DangerFileGenerator.swift"]
  RUN --> RJS["RunDangerJS.swift"]
  RJS --> DSL["DangerDSL.swift"]
  GEN --> DEP["PackageManager.swift"]
  DSL --> GH["GitHubDSL.swift"]
```

## Essayer
```bash
brew install danger/tap/danger-swift
danger-swift ci
```

## Coût et pièges
Gratuit, mais demande Swift (5.8 pour la dernière version), Node pour danger-js et un jeton GitHub en CI. Mettre en cache `.build` ou `~/.danger-swift`.

## Ce que ce n'est pas
Ce n'est pas un linter : il exécute les règles que tu écris. Hors Mac, l'installation passe par un clone et `make install`. La maintenance est attribuée à une seule personne dans le README.

## Alternatives
Aucune nommée dans le README comme remplacement.

## Pour toi
À ignorer en data et MLOps, car les règles s'écrivent en Swift : sans code Swift dans l'équipe, la marche d'entrée ne se justifie pas.

