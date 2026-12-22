---
schema: 1
depot: PaperMC/Folia
source_readme_sha: 00ea4b21a0760aea
ecrite_le: 2026-12-22
nature: service
deploiement: compilation
prerequis: [beaucoup de RAM]
cout: gratuit
maturite: utilisable
gouvernance: communauté
alertes: [licence copyleft]
verdict: ignorer
---

# PaperMC/Folia

> **Fork du serveur Minecraft Paper** qui répartit le monde en régions traitées en parallèle.

## Le problème
Un serveur Minecraft exécute sa boucle sur un fil principal unique, qui sature quand les joueurs sont nombreux.

## Ce que ça fait vraiment
Regroupe les chunks chargés proches en régions indépendantes, chacune avec sa boucle à 20 TPS, sur un pool de fils.
Le dépôt contient surtout des fichiers `.patch`, appliqués à Paper puis compilés avec Gradle.
Fournit des ordonnanceurs par région et par entité pour les plugins.

## Comment c'est branché
```mermaid
flowchart TD
  T1["patch.sh"] --> P1["folia-api/paper-patches"]
  T1 --> P2["folia-server/minecraft-patches"]
  T1 --> P3["folia-server/paper-patches"]
  T3["REGION_LOGIC.md"] --> P2
  P2 --> B1["build.gradle.kts"]
  B2["settings.gradle.kts"] --> B1
```

## Essayer
Aucune commande documentée dans le README ; il renvoie aux téléchargements de papermc.io.

## Coût et pièges
Matériel conseillé : au moins 16 cœurs physiques. L'allocation des fils se règle à la main. Java requis.
Les plugins doivent être déclarés `folia-supported: true` ; attendre une compatibilité nulle avec l'existant.

## Ce que ce n'est pas
Pas un remplacement de Paper : plusieurs API sont cassées (scoreboard, chargement de mondes, `teleport`).
Utile surtout pour des joueurs dispersés, pas pour un petit serveur.

## Alternatives
Paper : à préférer si tu dépends de plugins existants.

## Pour toi
Hors sujet métier ; seule la conception du parallélisme par régions mérite une lecture par curiosité.

