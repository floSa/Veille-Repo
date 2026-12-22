---
schema: 1
depot: FrSkyRC/ETHOS-Feedback-Community
source_readme_sha: 6587c81f00abc5d7
ecrite_le: 2026-12-22
nature: doc
deploiement: rien à installer
prerequis: [compte à créer]
cout: gratuit
maturite: utilisable
gouvernance: entreprise
alertes: [licence non déclarée]
verdict: ignorer
---

# FrSkyRC/ETHOS-Feedback-Community

> **Suivi des bugs** du firmware Ethos des radiocommandes FrSky, pour leurs utilisateurs.

## Le problème
Le constructeur a besoin de signalements bien décrits pour corriger le firmware.

## Ce que ça fait vraiment
Sert de gestionnaire d'issues, avec un wiki et des manuels en plusieurs langues.
Héberge aussi des scripts Lua, des traductions CSV et JSON, des aides et des fichiers audio.
Ces ressources sont consommées par le système embarqué.

## Comment c'est branché
```mermaid
flowchart TD
  A["README.md et issues"] --> B["lua/frsky/"]
  B --> C["lua/modules/"]
  D["translations/ethos/"] --> B
  E["audio/"] --> B
  F["help/"] --> B
```

## Essayer
Aucune commande documentée.

## Coût et pièges
Gratuit, mais il faut une radio FrSky sous Ethos ; aucune licence déclarée.

## Ce que ce n'est pas
Ce n'est pas le code source du firmware.
Les demandes hors bug sont à éviter.

## Alternatives
Aucune nommée dans le README.

## Pour toi
À ignorer, car cela ne concerne que les pilotes de modèles réduits.

