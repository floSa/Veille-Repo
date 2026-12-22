---
schema: 1
depot: signalapp/Signal-Server
source_readme_sha: 99fe52bf92a16348
ecrite_le: 2026-12-22
nature: service
deploiement: compilation
prerequis: [service tiers]
cout: gratuit
maturite: éprouvé
gouvernance: entreprise
alertes: [licence copyleft]
verdict: ignorer
---

# signalapp/Signal-Server

> **Serveur de la messagerie chiffrée Signal**, publié pour qui veut lire ou auditer son code.

## Le problème
Sans code serveur public, on ne peut pas vérifier ce que l'infrastructure d'une messagerie chiffrée fait des messages.

## Ce que ça fait vraiment
Projet Maven multi-modules : la logique est dans `service/src`, les clients arrivent par `websocket-resources`.
FoundationDB sert au stockage, `integration-tests` vérifie l'ensemble.
Le protocole est documenté à part, sur le site de Signal.

## Comment c'est branché
```mermaid
flowchart TD
  POM["pom.xml + mvnw"] --> SS["service/src"]
  WS["websocket-resources/src"] --> SS
  AD["api-doc/src et grpc"] --> SS
  CFG["service/config sample.yml"] --> SS
  IT["integration-tests/src"] --> SS
  SS --> FDB["FoundationDB"]
```

## Essayer
```bash
./mvnw clean test
```

## Coût et pièges
Java et la bibliothèque cliente FoundationDB sont requis.
Aucun support technique direct, seulement un forum communautaire non officiel. Logiciel cryptographique soumis à des règles d'export.

## Ce que ce n'est pas
Ce n'est pas un serveur de messagerie prêt à héberger : le README ne décrit ni déploiement ni exploitation.
L'AGPL-3.0 impose de publier les modifications d'un service exposé.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À ignorer : intéressant à lire pour l'architecture d'une messagerie, mais sans usage pour des travaux data ou MLOps.

