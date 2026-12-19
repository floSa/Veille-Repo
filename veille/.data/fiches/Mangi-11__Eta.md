---
schema: 1
depot: Mangi-11/Eta
source_readme_sha: 55314ef1889aaf14
ecrite_le: 2026-12-19
nature: app
deploiement: binaire
prerequis: [clé d'API]
cout: clé d'API à ta charge
maturite: expérimental
gouvernance: une personne
alertes: [licence copyleft, mainteneur unique]
verdict: ignorer
---

# Mangi-11/Eta

> Assistant IA système pour Android 14+ : agent mobile qui lit tes données et agit dans les applications.

## Le problème
Les assistants préinstallés par les fabricants sont fermés, attachés à leur modèle et à leurs scénarios, tandis que les agents mobiles tiers restent des applis isolées.

## Ce que ça fait vraiment
Une appli Android qui devient l'assistant par défaut (appui long sur le bouton d'alimentation). Contexte personnel : notifications, SMS, appels, photos, santé, presse-papiers, et mémoire Xiaobu sur ColorOS. Actions natives (agenda, alarmes, réglages) et GUI par accessibilité, avec écran virtuel en arrière-plan sur appareil rooté ou LSPosed. Runtime d'agent avec sous-agents, tâches planifiées, terminal PTY, Linux PRoot, génération d'images, MCP, skills, personnages SillyTavern. Interface et README en chinois.

## Comment c'est branché
Schéma simplifié d'après la fiche, sans diagramme fourni.
```mermaid
flowchart TD
  A[Bouton alimentation] --> B[Assistant Eta]
  B --> C[Agent Runtime et sous-agents]
  C --> D[Fournisseur de modèle BYOK]
  C --> E[Outils système et contexte]
  C --> F[Écran virtuel Root LSPosed]
  C --> G[Linux PRoot et MCP]
```

## Essayer
Aucune commande n'est documentée : télécharger l'APK depuis les Releases, ajouter une clé d'API (ou un abonnement Codex ou Grok) dans « Modèles », puis accorder les permissions.

## Coût et pièges
Gratuit, mais les modèles sont à ta charge et le contexte (images, notifications, résultats d'outils) part vers le fournisseur choisi. Les meilleures fonctions exigent root ou LSPosed. Les contributions externes sont fermées.

## Ce que ce n'est pas
Pas un assistant du fabricant : l'intégration dépend de ROM précises (ColorOS, HyperOS). Pas utilisable hors Android 14+.

## Alternatives
Aucune alternative citée dans le README (Pi Coding Agent et OmniBot sont des références).

## Pour toi
À ignorer : agent mobile très dépendant de ROM chinoises, avec un accès profond aux données privées, hors de ta chaîne data / IA / MLOps.

