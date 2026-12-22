---
schema: 1
depot: Xanerix/guoapp
source_readme_sha: 0b184ba07f1b6f09
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: expérimental
gouvernance: une personne
alertes: [licence copyleft, mainteneur unique, télémétrie]
verdict: ignorer
---

# Xanerix/guoapp

> **Lecteur vidéo Flutter** de courts drames chinois, pour téléphone, tablette, ordinateur et télévision.

## Le problème
Regarder des séries courtes de sites tiers sur plusieurs appareils demande une application adaptée à chacun.

## Ce que ça fait vraiment
Parcourt, lit et télécharge des épisodes depuis des sources installées en modules (la source Hongguo est intégrée). Gère suivi, historique, multi-utilisateurs et sauvegardes. Envoie des statistiques anonymes désactivables.

## Comment c'est branché
```mermaid
flowchart TD
  UI["lib/ui"] --> LIB["lib"]
  LIB --> BR["native/bridge main.go"]
  BR --> CORE["native/core"]
  LIB --> MK["packages/media_kit_video"]
  MPV["native/linux_mpv darwin_mpv"] --> MK
  LIB --> WK["worker statistiques"]
```

## Essayer
Installation par paquets depuis les Releases. Sur macOS, avant le premier lancement :
```bash
xattr -dr com.apple.quarantine /Applications/小果影视.app
```

## Coût et pièges
Paquets iOS non signés et macOS non notarié. Projet en développement : les données peuvent être perdues à une mise à jour. Les modules installés manuellement ne sont pas vérifiés.

## Ce que ce n'est pas
Pas un service autorisé : aucun lien avec les éditeurs des sites sources, et l'auteur demande de ne pas diffuser l'application publiquement. Interface en chinois.

## Alternatives
Le README indique une adaptation du code de fish2018, sans proposer d'alternative.

## Pour toi
Ignorer : application de visionnage aux droits incertains, sans rapport avec un travail data ou IA.

