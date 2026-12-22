---
schema: 1
depot: Nxer/Twist-Space-Technology-Mod
source_readme_sha: 3d0b3f950b8972cb
ecrite_le: 2026-12-22
nature: extension
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: communauté
alertes: [licence copyleft]
verdict: ignorer
---

# Nxer/Twist-Space-Technology-Mod

> **Mod d'extension** non officiel pour les joueurs du modpack Minecraft GTNH.

## Le problème
Des joueurs de GT New Horizons veulent ajouter leurs propres idées de machines et de contenu en gardant l'équilibre du modpack.

## Ce que ça fait vraiment
Le mod ajoute du contenu à GTNH, avec des paramètres modifiables dans un fichier de configuration. Des versions correspondent à chaque version du modpack ; seule la branche récente est maintenue.

## Comment c'est branché
```mermaid
flowchart TD
  deps["dependencies.gradle"] --> build["build.gradle"]
  repos["repositories.gradle"] --> build
  build --> src["src/main"]
  upd["lang_comment_updater.kts"] --> lang["fichiers .lang en et zh"]
  lang --> src
```

## Essayer
Aucune commande documentée dans le README.

## Coût et pièges
Il faut le modpack GTNH à la version correspondante. Après mise à jour, réinitialiser `GregTech.lang` et `TwistSpaceTechnology.cfg`.

## Ce que ce n'est pas
Ce n'est pas un mod officiel de GTNH, et le README demande de ne pas en parler sur les forums officiels.

## Alternatives
Aucune nommée dans le README.

## Pour toi
À ignorer : contenu de jeu vidéo, sans rien de transposable à un travail data.

