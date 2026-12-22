---
schema: 1
depot: broadinstitute/sam
source_readme_sha: 88a05983959ed891
ecrite_le: 2026-12-22
nature: service
deploiement: docker
prerequis: [Docker, service tiers]
cout: gratuit
maturite: éprouvé
gouvernance: entreprise
alertes: []
verdict: surveiller
---

# broadinstitute/sam

> **Service IAM** en Scala à base de politiques, pour plateformes comme Terra.

## Le problème
Chaque application réimplémente qui peut faire quoi sur quelle ressource.

## Ce que ça fait vraiment
Une politique associe des sujets (utilisateurs, groupes) à des actions et rôles sur une ressource.
Ressources hiérarchiques, politiques publiques, types définis en configuration.
Synchronise des groupes Google et des comptes de service. L'authentification est faite en amont.

## Comment c'est branché
```mermaid
flowchart TD
  CONF["reference.conf"] --> MAIN["src/main"]
  SBT["build.sbt"] --> MAIN
  MAIN --> DOCK["docker/"]
  DOCK --> AUTO["automation/"]
  MAIN --> PACT["pact4s/"]
  MAIN --> GEN["codegen_java/"]
```

## Essayer
```bash
./docker/build.sh jar -d build
sh docker/run-postgres.sh start
sh docker/run-proxy.sh start
sbt run
```

## Coût et pièges
JDK 17, sbt et PostgreSQL ; le lancement local exige le VPN du Broad et des secrets internes.
L'intégration Google demande un domaine GSuite.

## Ce que ce n'est pas
Pas un fournisseur d'identité : OAuth et le proxy OIDC sont externes.
Pas conçu pour un lancement facile hors du Broad.

## Alternatives
Non documenté.

## Pour toi
À surveiller comme référence de modèle d'autorisation sur des données de recherche, sans l'adopter : trop lié à l'infrastructure du Broad.

