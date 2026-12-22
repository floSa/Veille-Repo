---
schema: 1
depot: mossyhub/openautolink
source_readme_sha: e5d9d1f9c9b37f3c
ecrite_le: 2026-12-22
nature: app
deploiement: autre
prerequis: [compte à créer]
cout: freemium
maturite: utilisable
gouvernance: une personne
alertes: [licence copyleft, mainteneur unique]
verdict: ignorer
---

# mossyhub/openautolink

> **Application Android Automotive qui affiche Android Auto ou CarPlay sur l'écran du véhicule.**

## Le problème
Certaines voitures sous Android Automotive OS n'offrent pas la projection du téléphone.
L'alternative habituelle passe par un boîtier ou un dongle ajouté.

## Ce que ça fait vraiment
Une seule application gère Android Auto (USB et sans fil, avec appli compagnon) et CarPlay en USB.
Elle peut envoyer les cartes sur l'écran conducteur et fournit des données de véhicule électrique à Google Maps.
Le CarPlay sans fil ne fonctionne pas dans le véhicule du mainteneur.

## Comment c'est branché
```mermaid
flowchart TD
  COMP["companion/src - appli compagnon"] --> APP["app/src - appli AAOS"]
  CP["carplay-lab/src"] --> APP
  APP --> BR["bridge/openautolink"]
  BR --> SBC["bridge/sbc"]
  DB["desktop-builder/oal_builder - AAB"] --> PK["desktop-builder/packaging"]
  SC["scripts - build android"] --> APP
```

## Essayer
Aucune commande shell documentée. L'installation sur GM passe par la création d'un AAB sur oal.mossyg.com puis par un test interne Google Play.

## Coût et pièges
Frais Google Play de 25 $ à la première inscription ; CarPlay demande ta propre paire d'authentification.
Sur GM, deux invites USB à chaque branchement ; la vidéo conducteur remplace le guidage natif.

## Ce que ce n'est pas
Ce n'est pas un produit certifié par Apple, ni un remplacement du système de la voiture.
L'APK ne s'installe pas par sideload sur un GM verrouillé.

## Alternatives
Aucune nommée dans le README.

## Pour toi
Ignorer : projet embarqué automobile, hors de ton champ data et IA, sauf si tu roules en GM sous AAOS.

