---
schema: 1
depot: apache/nifi
source_readme_sha: 0d1019aa65d49b67
ecrite_le: 2026-12-22
nature: service
deploiement: binaire
prerequis: [beaucoup de RAM]
cout: gratuit
maturite: éprouvé
gouvernance: fondation
alertes: []
verdict: surveiller
---

# apache/nifi

> **Plateforme de flux de données** avec conception visuelle, garantie de livraison et traçabilité.

## Le problème
Relier de nombreuses sources et destinations avec des scripts laisse sans reprise sur erreur ni trace de ce qui a transité.

## Ce que ça fait vraiment
Interface web pour dessiner, piloter et surveiller des pipelines versionnés. Priorisation, reprises avec backoff, mise en grappe, lignage en graphe. Processeurs extensibles, y compris en Python natif, API REST, authentification OIDC ou SAML.

## Comment c'est branché
```mermaid
flowchart TD
  UI["Interface web"] --> RUN["Moteur de pipelines"]
  API["API REST"] --> RUN
  RUN --> EXT["Systèmes de données"]
  RUN --> PROV["Provenance"]
  C2["MiNiFi C2"] --> RUN
```

## Essayer
```bash
./mvnw install -T1C -am -pl :nifi-assembly
./bin/nifi.sh start
grep Generated logs/nifi-app*log
```

## Coût et pièges
Gratuit. Java 21 requis, Python 3.10 en option. Identifiants générés au premier lancement et certificat autosigné sur `https://localhost:8443/nifi`, à remplacer en production.

## Ce que ce n'est pas
Ce n'est pas un orchestrateur de tâches par lots ni un moteur d'entraînement. Le RAM n'est pas chiffré dans le README.

## Alternatives
Aucune nommée dans le README.

## Pour toi
Solide pour l'ingestion continue avec lignage en entreprise ; si tes flux sont des lots planifiés en Python, un orchestrateur plus léger suffit.

