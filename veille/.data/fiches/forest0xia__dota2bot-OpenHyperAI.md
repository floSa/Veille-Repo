---
schema: 1
depot: forest0xia/dota2bot-OpenHyperAI
source_readme_sha: a8432e720f84fbbb
ecrite_le: 2026-12-22
nature: extension
deploiement: autre
prerequis: [compte à créer]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [mainteneur unique]
verdict: ignorer
---

# forest0xia/dota2bot-OpenHyperAI

> **Scripts de bots Lua pour jouer contre l'ordinateur en salon personnalisé Dota 2.**

## Le problème
Les bots d'origine jouent de façon limitée et ne couvrent pas bien tous les héros.

## Ce que ça fait vraiment
Gère 127 héros : choix, voies, poussée, défense, achats et compétences, avec commandes de chat et personnalisation. Un mode FretBots donne des bonus aux bots. Le code évolue vers TypeScript compilé en Lua.

## Comment c'est branché
```mermaid
flowchart TD
  HERO["hero_selection.lua"] --> BOT["bot_generic.lua"]
  BOT --> MODE["mode_*_generic.lua"]
  MODE --> FUN["FunLib/jmz_func.lua"]
  BOT --> LIB["BotLib/hero_*.lua"]
  CUS["Customize/general.lua"] --> HERO
  TS["typescript/"] --> FUN
```

## Essayer
Aucune commande shell documentée : s'abonner sur le Steam Workshop, créer un salon en Local Host et lancer la partie.

## Coût et pièges
Dota 2 et un compte Steam. Chaque patch du jeu peut casser des héros.

## Ce que ce n'est pas
Ce n'est pas une IA apprise : ce sont des règles écrites à la main, limitées par l'API de Valve.

## Alternatives
Aucune nommée comme dépôt dans le README.

## Pour toi
Ignorer, car il n'y a ni apprentissage ni jeu de données, seulement des heuristiques propres à Dota 2.

