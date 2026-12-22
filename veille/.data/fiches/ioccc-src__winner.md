---
schema: 1
depot: ioccc-src/winner
source_readme_sha: b50f42c6d0992cd3
ecrite_le: 2026-12-22
nature: liste
deploiement: compilation
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: [licence copyleft]
verdict: ignorer
---

# ioccc-src/winner

> **Archive des programmes gagnants** du concours de code C obscurci, depuis 1984.

## Le problème
Les subtilités du C et les effets d'un mauvais style se comprennent mal en théorie. Des exemples extrêmes les montrent.

## Ce que ça fait vraiment
Range les entrées par année puis par auteur, avec sources, Makefile, remarques des juges et métadonnées. Le README explique comment les décortiquer : prétraitement, indentation, lint, compilation.

## Comment c'est branché
```mermaid
flowchart TD
  I["index.html"] --> R["README.md"]
  MK["Makefile"] --> Y["2024/"]
  Y --> FL[".filelist"]
  Y --> E[".entry.json"]
  Y --> C["1337.mk"]
  CSS["ioccc.css"] --> I
```

## Essayer
```bash
sed -e '/^#.*include/d' prog.c | cc -E
```

## Coût et pièges
Il faut un compilateur C. Certains programmes ne compilent plus sans retouches. Le README parle de domaine public alors que le catalogue indique CC-BY-SA-4.0.

## Ce que ce n'est pas
Pas un modèle de style : les auteurs demandent de ne pas coder ainsi. Pas une bibliothèque réutilisable.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
Ignorer pour le travail : lecture de curiosité, sans application data ou MLOps.

