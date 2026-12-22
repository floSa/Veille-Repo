---
schema: 1
depot: mierau/hotline
source_readme_sha: 5d709a0b3c21fccc
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: []
verdict: ignorer
---

# mierau/hotline

> **Client macOS moderne pour les communautés du protocole Hotline de 1997.**

## Le problème
Les serveurs Hotline encore actifs ne se rejoignent qu'avec d'anciens logiciels Mac.

## Ce que ça fait vraiment
Liste les trackers, se connecte à plusieurs serveurs, gère discussion, messages privés et actualités.
Parcourt, télécharge et envoie des fichiers.
iOS n'a qu'une partie des fonctions.

## Comment c'est branché
```mermaid
flowchart TD
  mac["MacApp.swift"] --> state["Hotline/State"]
  mac --> macv["Hotline/macOS"]
  macv --> state
  state --> models["Hotline/Models"]
  state --> lib["Hotline/Library"]
  tests["HotlineTests"] --> state
```

## Essayer
Aucune commande documentée : télécharger la dernière version publiée.

## Coût et pièges
Gratuit, macOS Sequoia 15.7 minimum, avec une politique de deux versions majeures prises en charge.

## Ce que ce n'est pas
Ce n'est pas un serveur. Les versions iPadOS et visionOS sont encore en chantier, et la gestion de fichiers manque.

## Alternatives
- jhalter/mobius : logiciel serveur, complément pour héberger le sien.

## Pour toi
Ignorer, car c'est un projet nostalgique sans usage data ou IA.

