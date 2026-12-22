---
schema: 1
depot: keleus/BewlyCat
source_readme_sha: b1e84d4effded855
ecrite_le: 2026-12-22
nature: extension
deploiement: rien à installer
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [licence à vérifier, mainteneur unique]
verdict: ignorer
---

# keleus/BewlyCat

> **Extension navigateur** qui refond l'interface du site Bilibili, dérivée de BewlyBewly.

## Le problème
L'interface de Bilibili manque de réglages de navigation et de lecture.

## Ce que ça fait vraiment
Remplace accueil, recherche et barre supérieure, ajoute raccourcis, filtres de recommandations, mémorisation de vitesse, égalisation du volume et tri des favoris.

## Comment c'est branché
```mermaid
flowchart TD
  CS["contentScripts index.ts"] --> APP["App.vue"]
  APP --> H["Home.vue"]
  H --> V["VideoCard.vue"]
  V --> API["api.ts"]
  API --> BG["background index.ts"]
  CS --> P["inject index.ts"]
  P --> L["localLoudness.ts"]
```

## Essayer
Aucune commande documentée : installer depuis les magasins Chrome, Edge ou Firefox, ou charger `extension.zip`.

## Coût et pièges
Gratuit. Publication sur les magasins parfois retardée ; l'API de Bilibili peut changer.

## Ce que ce n'est pas
Pas un client Bilibili : l'auteur interdit tout empaquetage en application. Safari non pris en charge.

## Alternatives
- BewlyBewly : le projet de base, sans les ajouts de ce fork.

## Pour toi
Ignorer : confort sur un site vidéo chinois, sans apport professionnel.

