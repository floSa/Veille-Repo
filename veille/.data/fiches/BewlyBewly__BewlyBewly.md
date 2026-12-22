---
schema: 1
depot: BewlyBewly/BewlyBewly
source_readme_sha: 245d9d9a3afdd547
ecrite_le: 2026-12-22
nature: extension
deploiement: autre
prerequis: [compte à créer]
cout: gratuit
maturite: utilisable
gouvernance: communauté
alertes: [archivé, dernier commit ancien, dépend d'un SaaS]
verdict: ignorer
---

# BewlyBewly/BewlyBewly

> **Extension de navigateur qui redessine l'interface de Bilibili, aujourd'hui archivée.**

## Le problème
L'interface d'origine de Bilibili est jugée chargée.
Les réglages natifs ne permettent pas de la repenser.

## Ce que ça fait vraiment
Remplace l'accueil et plusieurs pages par une interface inspirée de YouTube et visionOS.
Écrite en Vue à partir du modèle vitesse-webext, pour Chrome, Edge et Firefox.
Le mode sombre ne couvre que les pages courantes.

## Comment c'est branché
```mermaid
flowchart TD
  MAN["src/manifest.ts"] --> BG["background/index.ts"]
  MAN --> CS["contentScripts/index.ts"]
  CS --> APP["App.vue"]
  APP --> HOME["Home.vue"]
  HOME --> API["utils/api.ts"]
  API --> MSG["messageListeners"]
```

## Essayer
Aucune commande documentée dans le README : installer depuis les boutiques ou charger `extension.zip` en mode développeur.

## Coût et pièges
La permission « tabs » déclenche un avertissement sur l'historique, que le README dit ne pas exploiter.
Plus aucun correctif à attendre.

## Ce que ce n'est pas
Pas une amélioration des fonctions : surtout de l'apparence.
La version Safari (BLBewly) n'est pas suivie par le projet.

## Alternatives
- the1812/Bilibili-Evolved : cité comme source de fonctions, à préférer pour un outil d'ajustement de Bilibili.

## Pour toi
À ignorer : archivé et limité à Bilibili, sans intérêt pour la data.

