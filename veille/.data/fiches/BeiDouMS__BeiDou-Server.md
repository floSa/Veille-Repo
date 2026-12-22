---
schema: 1
depot: BeiDouMS/BeiDou-Server
source_readme_sha: 75217a1aa9e5ac1b
ecrite_le: 2026-12-22
nature: service
deploiement: compilation
prerequis: [Node]
cout: gratuit
maturite: utilisable
gouvernance: communauté
alertes: [licence copyleft]
verdict: ignorer
---

# BeiDouMS/BeiDou-Server

> **Émulateur de serveur MapleStory dérivé de Cosmic, localisé en chinois, avec administration web.**

## Le problème
Faire tourner un serveur privé du jeu en chinois, avec une interface d'administration, demande beaucoup d'adaptations.

## Ce que ça fait vraiment
Serveur Java qui crée sa base et exécute les scripts selon la langue.
Expose une API versionnée sur le port 8686, documentée par Swagger.
Une interface Vue (`gms-ui`) l'administre ; client et serveur sont aussi fournis en releases.

## Comment c'est branché
```mermaid
flowchart TD
  POM["pom.xml"] --> SRC["gms-server/src"]
  SRC --> SC["gms-server/scripts"]
  SRC --> WZ["gms-server/wz"]
  UI["gms-ui/src"] -->|API 8686| SRC
  CF["gms-ui/config"] --> UI
```

## Essayer
```bash
npm install -g yarn
yarn install
yarn dev
```

## Coût et pièges
Gratuit. Demande OpenJDK 21, Maven et MySQL 8 minimum, plus Node 20 pour l'interface. Les images de l'interface viennent de maplestory.io.

## Ce que ce n'est pas
Ce n'est pas un projet officiel du jeu ; les droits sur ce jeu ne sont pas abordés. La configuration Docker vit dans un autre dépôt.

## Alternatives
- P0nk/Cosmic : le projet d'origine, non localisé.

## Pour toi
Ignorer, car c'est un serveur de jeu privé sans usage data et au cadre juridique incertain.

