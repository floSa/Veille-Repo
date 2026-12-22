---
schema: 1
depot: realnnpg/Glazed
source_readme_sha: 1498f553e54c9b7a
ecrite_le: 2026-12-22
nature: extension
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [licence à vérifier, mainteneur unique]
verdict: ignorer
---

# realnnpg/Glazed

> **Addon de triche** pour Meteor Client, destiné aux joueurs du serveur Minecraft DonutSMP.

## Le problème
Les joueurs veulent automatiser les tâches répétitives du serveur et repérer bases et joueurs.

## Ce que ça fait vraiment
Ajoute 66 modules : ventes et commandes automatiques, détection visuelle de blocs et d'entités, macros de combat.
Intègre ExploitPreventer, un mod contre les exploits.
Se compile avec Gradle et des jars locaux.

## Comment c'est branché
```mermaid
flowchart TD
  A["build.gradle.kts"] --> E["src/main modules"]
  H["libs/exploitpreventer jar"] --> E
  J["libs/opensesame-core jar"] --> E
  E --> F["meteor-addon-list.json"]
```

## Essayer
Aucune commande documentée : déposer Meteor Client, Baritone, Fabric API et l'addon dans `.minecraft/mods`.

## Coût et pièges
Risque de bannissement et de perte d'objets, assumé par le README, qui conseille un compte secondaire.
Des jars préconstruits sont inclus.

## Ce que ce n'est pas
Pas un mod neutre : c'est un avantage déloyal en multijoueur.
Peu utile hors DonutSMP.

## Alternatives
- Meteor Client : le client de base, avec ses modules intégrés.

## Pour toi
Ignorer : triche de jeu, sans intérêt professionnel et avec un risque de sanction.

