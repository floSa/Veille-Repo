---
schema: 1
depot: Sketchware-Pro/Sketchware-Pro
source_readme_sha: 0b17925f59fc3ada
ecrite_le: 2026-12-22
nature: app
deploiement: compilation
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: communauté
alertes: [licence à vérifier]
verdict: ignorer
---

# Sketchware-Pro/Sketchware-Pro

> **Mod** communautaire de Sketchware, pour créer des applications Android sans écrire beaucoup de code.

## Le problème
Sketchware n'est plus mis à jour depuis longtemps.

## Ce que ça fait vraiment
Transforme un projet visuel en manifeste, code d'activités et layouts XML, puis le compile sur l'appareil. Ajoute des fonctions à l'application d'origine.

## Comment c'est branché
```mermaid
flowchart TD
  A["app/src"] --> PB["a.a.a.ProjectBuilder"]
  PB --> J["a.a.a.Jx activités"]
  PB --> O["a.a.a.Ox layouts"]
  PB --> I["a.a.a.Ix manifeste"]
  L["app/libs sketch-classes.jar"] --> A
  G["build.gradle"] --> A
```

## Essayer
Aucune commande documentée : compiler avec Gradle, de préférence dans Android Studio.

## Coût et pièges
Mod d'une application tierce : statut juridique fragile selon ses auteurs eux-mêmes, et publication en boutique interdite.

## Ce que ce n'est pas
Pas un logiciel officiel, et le dépôt ne contient que de nombreuses classes, avec une partie en bibliothèque précompilée.

## Alternatives
non documenté

## Pour toi
À ignorer : droits incertains et aucun lien avec la data ou le MLOps.

