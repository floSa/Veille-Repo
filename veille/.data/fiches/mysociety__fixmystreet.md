---
schema: 1
depot: mysociety/fixmystreet
source_readme_sha: 5414b2939b111fd4
ecrite_le: 2026-12-22
nature: service
deploiement: autre
prerequis: [service tiers]
cout: gratuit
maturite: éprouvé
gouvernance: fondation
alertes: [licence à vérifier]
verdict: surveiller
---

# mysociety/fixmystreet

> **Plateforme de signalement** de problèmes de voirie, pour associations et collectivités.

## Le problème
Un habitant ne sait pas quelle autorité prévenir pour un nid-de-poule ou un lampadaire cassé.

## Ce que ça fait vraiment
L'usager situe le problème sur une carte, la plateforme détermine l'autorité et envoie le signalement par e-mail ou Open311.
Les signalements sont publics, commentables, avec alertes par e-mail ou RSS.
Des adaptations par collectivité ajoutent leurs couches d'actifs sur la carte.

## Comment c'est branché
```mermaid
flowchart TD
  R["Habitant"] --> UI["fixmystreet.js"]
  R --> Map["map-OpenLayers.js"]
  Map --> Rt["Routage vers l'autorité"]
  UI --> Rt
  Rt --> Send["Envoi e-mail ou Open311"]
  A["assets.js"] --> Map
```

## Essayer
```bash
vagrant up
script/server
script/test
```
`script/update` met à jour la copie de travail.

## Coût et pièges
Gratuit, mais une installation demande hébergement, données de découpage territorial et contacts des autorités. Licence à vérifier.

## Ce que ce n'est pas
Pas un outil clé en main pour un pays quelconque sans configuration. Ne résout pas les problèmes, il les transmet. Le README ne décrit pas l'architecture serveur.

## Alternatives
Aucune nommée dans le README.

## Pour toi
Surveiller : ses signalements géolocalisés et Open311 sont un bon modèle de données civiques, sans brique IA.

