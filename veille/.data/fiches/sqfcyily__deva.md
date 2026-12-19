---
schema: 1
depot: sqfcyily/deva
source_readme_sha: a74fe968cb37b35c
ecrite_le: 2026-12-19
nature: app
deploiement: binaire
prerequis: [clé d'API]
cout: clé d'API à ta charge
maturite: expérimental
gouvernance: une personne
alertes: [mainteneur unique]
verdict: surveiller
---

# sqfcyily/deva

> Agent IA de bureau local où une conversation peut devenir une équipe de rôles qui travaillent en parallèle.

## Le problème
Un assistant de code unique gère mal les chantiers qui se découpent en plusieurs dossiers, piles ou contextes.

## Ce que ça fait vraiment
Application Electron : rôles, membres d'équipe à contexte séparé, sous-agents, tâches planifiées, skills `SKILL.md`, serveurs MCP, mémoire locale, navigateur intégré, retour en arrière avec `/rewind`. Les données restent dans `~/.deva`. Un rôle intégré (« 小码酱 ») cible le jailbreak de modèles et la rétro-ingénierie.

## Comment c'est branché
Schéma simplifié d'après la fiche, sans diagramme fourni.
```mermaid
flowchart LR
  A["Conversation"] --> B["Rôle principal"]
  B --> C["Membres (sessions séparées)"]
  B --> D["Sous-agents"]
  B --> E["Skills / MCP"]
  B --> F["Fournisseur de modèle"]
```

## Essayer
```bash
pnpm install
pnpm dev
pnpm typecheck
pnpm package:linux
```
Binaires dans les Releases (installeurs Windows, macOS, Linux).

## Coût et pièges
Clé d'API d'un fournisseur de modèle à ta charge. Aucune fenêtre d'autorisation : fichiers et commandes s'exécutent sans validation, à utiliser sous contrôle de version. Installeurs non signés. Les bots Feishu et Telegram font passer les messages par leurs serveurs.

## Ce que ce n'est pas
Pas un simple assistant : des fonctions de contournement de protections de modèles et de logiciels sont mises en avant, à écarter si tu n'en veux pas. Les effets d'une commande ne s'annulent pas avec `/rewind`.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À surveiller : l'architecture multi-agents locale est instructive, mais l'absence de garde-fous et le rôle de jailbreak imposent un essai en bac à sable.

