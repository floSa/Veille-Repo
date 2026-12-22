---
schema: 1
depot: muyoou/st-memory-enhancement
source_readme_sha: 1e857f9b1e33bd7d
ecrite_le: 2026-12-22
nature: extension
deploiement: autre
prerequis: [service tiers, clé d'API]
cout: clé d'API à ta charge
maturite: utilisable
gouvernance: une personne
alertes: [licence non déclarée]
verdict: surveiller
---

# muyoou/st-memory-enhancement

> **Extension SillyTavern** qui ajoute au jeu de rôle une mémoire longue en tableaux éditables.

## Le problème
Un modèle oublie personnages, objets et événements au fil d'une longue conversation. La mémoire implicite dans le contexte ne se corrige pas à la main.

## Ce que ça fait vraiment
Stocke la mémoire dans des tables éditables, avec modèles de structure réutilisables. Génère des prompts et les injecte dans la conversation. Rafraîchit les tables par appel à un modèle configuré et peut les afficher dans le chat. Export des réglages en JSON.

## Comment c'est branché
```mermaid
flowchart TD
  EN["index.js"] --> ST["manager.js"]
  ST --> SH["sheet.js"]
  SH --> BA["base.js"]
  RF["absoluteRefresh.js"] --> ST
  RF --> PR["profile_prompts.js"]
  RF --> API["standaloneAPI.js"]
  EN --> CR["tablePushToChat.js"]
```

## Essayer
Aucune commande : installation depuis SillyTavern, menu `扩展` puis `安装拓展`, avec l'adresse :
```bash
https://github.com/muyoou/st-memory-enhancement
```

## Coût et pièges
Fonctionne seulement en mode « complétion de chat » de SillyTavern. Chaque rafraîchissement consomme des appels au modèle configuré. Documentation en chinois.

## Ce que ce n'est pas
Pas une base vectorielle ni une bibliothèque de mémoire pour agents : c'est un module lié à SillyTavern. Sans licence déclarée, la réutilisation du code n'est pas autorisée par défaut.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
Surveiller comme idée de conception : la mémoire structurée en tables éditables est transposable à un agent, mais le code sans licence ne se reprend pas.

