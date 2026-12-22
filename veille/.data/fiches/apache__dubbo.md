---
schema: 1
depot: apache/dubbo
source_readme_sha: 350bd965114cc3ce
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: autre
prerequis: [service tiers]
cout: gratuit
maturite: éprouvé
gouvernance: fondation
alertes: []
verdict: ignorer
---

# apache/dubbo

> **Framework RPC** et web pour construire des microservices, surtout en Java.

## Le problème
Relier des services nombreux demande découverte, répartition de charge et gestion des pannes.

## Ce que ça fait vraiment
Communication par Triple (compatible gRPC), Dubbo2 sur TCP ou REST.
Les consommateurs découvrent les fournisseurs dans un registre (Zookeeper, Nacos).
Routage, répartition, métriques, traçage et sécurité ; intégration Spring Boot.

## Comment c'est branché
```mermaid
flowchart TD
  CO["consommateur RPC"] --> P["protocoles RPC"]
  P --> PR["ServerService.java"]
  CO --> D["découverte"]
  D --> R["registre"]
  CL["invocation cluster"] --> RT["RouterChain.java"]
  CL --> LB["répartition de charge"]
```

## Essayer
Aucune commande documentée dans le README : il renvoie à un guide de démarrage en ligne.

## Coût et pièges
Java (JDK 1.8 à 21 pour la 3.3) requis. Un registre est nécessaire pour la découverte, à exploiter soi-même. Les versions 2.x sont en fin de vie.

## Ce que ce n'est pas
Pas un service mesh clé en main ni un outil d'inférence. Les autres langages sont des implémentations séparées.

## Alternatives
Aucune nommée dans le README.

## Pour toi
Ignorer : sauf plateforme Java existante, pour servir des modèles en Python il n'apporte rien.

