---
schema: 1
depot: ndmitchell/hlint
source_readme_sha: b95cb3c29d6210a1
ecrite_le: 2026-12-19
nature: outil
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: une personne
alertes: [licence à vérifier, mainteneur unique]
verdict: ignorer
---

# ndmitchell/hlint

> Outil qui suggère des améliorations pour du code Haskell, pour développeurs Haskell.

## Le problème
Le code Haskell contient des tournures lourdes ou redondantes qu'une revue manuelle repère mal.

## Ce que ça fait vraiment
Analyse chaque module isolément et propose des remplacements (par exemple `concatMap` à la place de `concat (map ...)`), avec niveau erreur, avertissement ou suggestion. Configuration par `.hlint.yaml`, règles personnalisées, rapport HTML, sortie SARIF, application automatique via `--refactor`. Intégré à plusieurs éditeurs, IDE et CI.

## Comment c'est branché
```mermaid
flowchart TD
  A["src/Main.hs"] --> B["src/CmdLine.hs"]
  B --> C["src/HLint.hs"]
  D["data/hlint.yaml"] --> C
  C --> E["src/GHC/All.hs"]
  E --> F["src/Apply.hs"]
  F --> H["src/Hint/Match.hs"]
  H --> J["src/Idea.hs"]
```

## Essayer
```bash
cabal update
cabal install hlint
hlint . --report
hlint . --default > .hlint.yaml
```

## Coût et pièges
Gratuit ; licence présente mais non identifiée par GitHub. Installation par cabal, donc chaîne Haskell nécessaire, ou binaire de release en CI. 339 issues ouvertes.

## Ce que ce n'est pas
Pas un vérificateur de types : il ignore les types et les noms en portée. Quelques suggestions peuvent changer la sémantique (laziness, types par défaut).

## Alternatives
Aucune alternative nommée dans le README (Splint, un autre plugin source, est cité comme intégration).

## Pour toi
À ignorer : linter Haskell, sans objet hors de cette langue.

