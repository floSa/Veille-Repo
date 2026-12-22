---
schema: 1
depot: SiftScience/sift-ios
source_readme_sha: ad201a10da58a056
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: autre
prerequis: [compte à créer, service tiers]
cout: payant
maturite: éprouvé
gouvernance: entreprise
alertes: [dépend d'un SaaS, télémétrie]
verdict: ignorer
---

# SiftScience/sift-ios

> **SDK iOS de détection de fraude** Sift, pour les développeurs d'applications clientes du service.

## Le problème
Détecter la fraude sur mobile suppose des signaux sur l'appareil et son utilisateur.

## Ce que ça fait vraiment
Collecte en arrière-plan des signaux de l'appareil, dont des indices de jailbreak.
Les compresse avant envoi à Sift.
Associe l'activité à un identifiant utilisateur ; la localisation peut être désactivée.

## Comment c'est branché
```mermaid
flowchart TD
  HELLO["HelloSift"] --> PUB["Sift/Public/Sift.h"]
  PUB --> SIF["Sift/ Objective-C"]
  SIF --> GZ["NSData+GZIP.m"]
  PKG["Package.swift"] --> SIF
  POD["Sift.podspec"] --> SIF
  UT["SiftTests"] --> SIF
```

## Essayer
```bash
pod install
carthage update
```

## Coût et pièges
Compte Sift avec identifiants obligatoire. La localisation est envoyée sauf désactivation : à déclarer aux utilisateurs.

## Ce que ce n'est pas
Ce n'est pas un moteur antifraude local.
Ce n'est pas utilisable sans le service Sift.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À ignorer sauf si tu es client Sift : les modèles restent côté fournisseur.

