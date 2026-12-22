---
schema: 1
depot: mulesoft/data-weave-cli
source_readme_sha: 00dd442e94786f77
ecrite_le: 2026-12-22
nature: outil
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: entreprise
alertes: []
verdict: surveiller
---

# mulesoft/data-weave-cli

> **Outil en ligne de commande** qui transforme JSON, XML, CSV et YAML avec le langage DataWeave.

## Le problème
Convertir et filtrer des données entre formats oblige à écrire des scripts jetables.

## Ce que ça fait vraiment
`dw run` applique un script à un fichier ou à l'entrée standard et choisit le format de sortie.
Des « spells » et un gestionnaire de dépendances Maven ajoutent des bibliothèques.
Le moteur est compilé en natif GraalVM et exposé à Node et Python.

## Comment c'est branché
```mermaid
flowchart TD
  DW["DWCLI.java"] --> PR["PicoRunScript.java"]
  PR --> NR["NativeRuntime.scala"]
  NR --> DM["MavenDependencyManager.scala"]
  NL["NativeLib.java"] --> SR["ScriptRuntime.java"]
  PY["runtime.py"] --> NL
  NJ["dataweave.ts"] --> NL
```

## Essayer
```bash
brew tap mulesoft-labs/data-weave
brew install dw
dw help
```

## Coût et pièges
Gratuit, BSD-3. La compilation demande GraalVM et Java 21+. Le langage lui-même est annoncé comme en cours d'ouverture, pas encore publié.

## Ce que ce n'est pas
Ce n'est pas la plateforme MuleSoft.
Ce n'est pas un moteur de traitement distribué.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À surveiller si tu jongles avec XML et JSON en shell ; sinon Python reste plus simple qu'un langage propriétaire à apprendre.

