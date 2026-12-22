---
schema: 1
depot: dayanch96/YTLite
source_readme_sha: d8c3f26c474b64a7
ecrite_le: 2026-12-22
nature: extension
deploiement: compilation
prerequis: [compte à créer]
cout: payant
maturite: utilisable
gouvernance: une personne
alertes: [licence non déclarée, mainteneur unique]
verdict: ignorer
---

# dayanch96/YTLite

> **Modification de l'application YouTube** sur iOS avec plus d'une centaine d'options.

## Le problème
L'application officielle offre peu de contrôle sur l'interface, le lecteur et l'export de contenus.

## Ce que ça fait vraiment
Injecte des réglages dans YouTube : téléchargements, personnalisation du flux et des onglets, gestes, qualité par défaut, SponsorBlock. La construction passe par un workflow GitHub Actions lancé depuis un fork.

## Comment c'est branché
```mermaid
flowchart TD
  main["YTLite.x"] --> ud["YTLUserDefaults.m"]
  set["Settings.x"] --> ud
  main --> ns["NSBundle+YTLite.m"]
  ns --> bun["YTLite.bundle"]
  side["Sideloading.x"] --> ns
  mk["Makefile"] --> main
```

## Essayer
Aucune commande : forker, lancer le workflow « Create YouTube Plus app » avec une IPA déchiffrée fournie par toi.

## Coût et pièges
Abonnement requis depuis la version 5.2. L'IPA déchiffrée n'est pas fournie pour raisons légales ; aucune licence déclarée.

## Ce que ce n'est pas
Pas une application officielle ni autorisée par YouTube, avec un risque pour le compte et au regard des conditions d'usage.

## Alternatives
Aucune nommée comme substitut dans le README.

## Pour toi
À ignorer : payant, juridiquement fragile et sans rapport avec ton métier.

