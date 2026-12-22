---
schema: 1
depot: Dwinovo/minecraft-numen
source_readme_sha: 55fd2176d8471199
ecrite_le: 2026-12-22
nature: extension
deploiement: binaire
prerequis: [clé d'API]
cout: clé d'API à ta charge
maturite: utilisable
gouvernance: une personne
alertes: [licence copyleft, mainteneur unique]
verdict: surveiller
---

# Dwinovo/minecraft-numen

> Mod Minecraft où un agent LLM incarne un joueur et exécute des tâches demandées en langage naturel.

## Le problème
Les agents incarnés pilotant Minecraft demandent souvent un outillage externe. Un appel d'outil par action coûte cher et reste lent.

## Ce que ça fait vraiment
Le modèle écrit des programmes Lua en bac à sable qui enchaînent des actions atomiques (mouvement, minage, construction), des dizaines d'étapes par appel.
Il accepte les protocoles OpenAI et Anthropic, et peut tourner en serveur MCP piloté par Claude Code, Codex ou Cursor.
Des plugins étendent l'API Lua à d'autres mods.

## Comment c'est branché
```mermaid
flowchart TD
  UI["ui"] --> AG["agent"]
  MC["mcp"] --> AG
  AG --> AI["ai - clients LLM"]
  AG --> LU["lua - bac à sable"]
  LU --> PM["plugins/minecraft"]
  AG --> DB["db"]
  FB["numen-api/fabric"] --> CM["numen-api/common"]
```

## Essayer
Aucune commande documentée : installer le mod « Numen » depuis CurseForge, ouvrir le panneau (`G` ou `N` selon la version), saisir une clé API et invoquer un agent.

## Coût et pièges
Minecraft, Fabric, Forge ou NeoForge et Java 17 à 25 selon la version. Chaque joueur paie ses tokens ; en mode MCP, la consommation va sur le client externe et le persona n'est pas transmis.

## Ce que ce n'est pas
Ni un benchmark d'agents ni une bibliothèque autonome. Aucune mesure de réussite n'est publiée.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À surveiller : l'idée de faire écrire du code Lua au modèle plutôt qu'enchaîner des appels d'outils se transpose à la conception d'agents.

