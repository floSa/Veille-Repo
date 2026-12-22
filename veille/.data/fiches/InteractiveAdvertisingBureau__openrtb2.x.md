---
schema: 1
depot: InteractiveAdvertisingBureau/openrtb2.x
source_readme_sha: b4732686c1ba8f23
ecrite_le: 2026-12-22
nature: doc
deploiement: rien à installer
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: fondation
alertes: [licence non déclarée]
verdict: ignorer
---

# InteractiveAdvertisingBureau/openrtb2.x

> **Spécification OpenRTB 2.6 et suivantes pour les enchères publicitaires en temps réel.**

## Le problème
Sans protocole commun, les plateformes publicitaires ne peuvent pas échanger enchères et réponses de façon interopérable.

## Ce que ça fait vraiment
La spécification est dans `2.6.md`, avec un guide d'implémentation.
Un schéma protobuf traduit les objets d'enchère.
Publication à peu près mensuelle ; la version majeure ne change qu'en cas de rupture.

## Comment c'est branché
```mermaid
flowchart TD
  R["README.md"] --> S["2.6.md"]
  R --> I["implementation.md"]
  S --> P["openrtb.proto"]
  I --> P
  M["proto/Makefile"] --> P
```

## Essayer
Aucune commande documentée : on lit la spécification.

## Coût et pièges
Lecture gratuite, mais aucune licence déclarée au catalogue.
Le README exclut toute garantie et laisse la conformité (RGPD) à l'utilisateur.

## Ce que ce n'est pas
Pas un serveur d'enchères ni un SDK.
Le numéro de version seul ne suffit pas à repérer les ajouts mensuels : regarder le code date.

## Alternatives
- InteractiveAdvertisingBureau/AdCOM : le modèle d'objets publicitaires commun, complémentaire.

## Pour toi
Ignorer, sauf mission adtech : c'est alors la référence pour comprendre les champs des flux d'enchères.

