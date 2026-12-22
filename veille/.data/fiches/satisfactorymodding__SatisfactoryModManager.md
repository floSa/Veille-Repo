---
schema: 1
depot: satisfactorymodding/SatisfactoryModManager
source_readme_sha: 175aca78da7ce83d
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: [licence copyleft]
verdict: ignorer
---

# satisfactorymodding/SatisfactoryModManager

> **Gestionnaire de mods pour le jeu Satisfactory, avec installation en un clic.**

## Le problème
Installer des mods et leurs dépendances à la main provoque erreurs et conflits de versions.

## Ce que ça fait vraiment
Installe les mods et leurs dépendances, signale les mises à jour et gère des profils partageables.
Application Wails : backend Go et interface Svelte, qui interroge l'API des mods en GraphQL.

## Comment c'est branché
```mermaid
flowchart TD
  MN["main.go"] --> FC["backend/ficsitcli"]
  MN --> AU["backend/autoupdate"]
  FC --> INF["installfinders"]
  FS["frontend/src"] --> MN
  GQ[".graphqlrc.yml"] --> FS
  FC --> UT["backend/utils"]
```

## Essayer
```bash
wails dev
wails build
```

## Coût et pièges
Il faut posséder Satisfactory.
Compiler demande Go, pnpm, Node et Wails aux versions fixées par la CI.

## Ce que ce n'est pas
Pas un gestionnaire de mods pour d'autres jeux.

## Alternatives
Aucune nommée dans le README.

## Pour toi
À ignorer : outil de joueur ; au mieux un exemple d'application Wails.

