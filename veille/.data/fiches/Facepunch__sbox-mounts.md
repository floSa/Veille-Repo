---
schema: 1
depot: Facepunch/sbox-mounts
source_readme_sha: b4d2e57f92df0a77
ecrite_le: 2026-12-19
nature: bibliothèque
deploiement: compilation
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: entreprise
alertes: [licence non déclarée]
verdict: ignorer
---

# Facepunch/sbox-mounts

> Les « mounts » de s&box : chargent le contenu de jeux Steam possédés (cartes, modèles, sons) dans s&box.

## Le problème
Le contenu de jeux Steam déjà possédés n'est pas utilisable tel quel dans s&box.

## Ce que ça fait vraiment
Chaque mount convertit à l'exécution les cartes, modèles, matériaux, sons et animations d'un jeu Steam installé en ressources s&box. Le README liste, par moteur (Source 1 et 2, GoldSrc, Unity, id Tech, etc.), ce qui est pris en charge : complet, partiel ou inconnu.

## Comment c'est branché
Schéma simplifié d'après la fiche, sans diagramme fourni.

```mermaid
flowchart LR
  A[Jeu Steam installé] --> B[Mount par moteur .sbproj]
  B --> C[Conversion à l'exécution]
  C --> D[Ressources s&box]
  D --> E[Mode Sandbox et jeux workshop]
```

## Essayer
```bash
BuildMounts.bat
```
Cette commande construit et copie les mounts dans `game/mounts/` de l'installation s&box.

## Coût et pièges
Il faut s&box (Steam, branche staging) et posséder les jeux concernés. `BuildMounts.bat` est un script Windows. Aucune licence déclarée : droits de réutilisation du code à clarifier.

## Ce que ce n'est pas
Ce n'est pas un outil autonome : il n'a de sens que dans s&box. Il ne fournit pas le contenu des jeux, seulement la conversion. La couverture varie beaucoup selon le jeu.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
Ignorer : spécifique au jeu vidéo et à s&box, sans usage data, IA ou MLOps, et sans licence déclarée.

