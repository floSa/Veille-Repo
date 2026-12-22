---
schema: 1
depot: Axorax/awesome-free-apps
source_readme_sha: 594a962ba78d0c08
ecrite_le: 2026-12-22
nature: liste
deploiement: rien à installer
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: communauté
alertes: [licence à vérifier]
verdict: ignorer
---

# Axorax/awesome-free-apps

> **Liste classée d'applications gratuites pour Windows, macOS et Linux.**

## Le problème
Trouver un outil gratuit fiable par catégorie oblige à fouiller des sources éparses.

## Ce que ça fait vraiment
Classe les applications par domaine avec la plateforme, le caractère open source et les recommandations. Un script génère des listes filtrées, vérifiées par des tests ; une liste mobile et une liste d'applications archivées existent.

## Comment c'est branché
```mermaid
flowchart TD
  contrib["contributing.md"] --> readme["README.md"]
  readme --> idx["index.js"]
  idx --> win["windows-only.md"]
  idx --> oss["open-source-only.md"]
  test["index.test.js"] --> idx
```

## Essayer
Aucune commande documentée : parcourir la liste.

## Coût et pièges
La liste est gratuite, mais certaines applications citées ont des offres payantes. Les marques open source sont incomplètes. Certaines entrées, comme Atom ou Amazon Lumberyard, sont anciennes.

## Ce que ce n'est pas
Pas une sélection testée ni une garantie de sécurité.

## Alternatives
Aucune liste alternative nommée dans la partie lue du README.

## Pour toi
À ignorer comme veille : trop généraliste, on la consulte seulement pour un besoin ponctuel.

