---
schema: 1
depot: vaadin/flow
source_readme_sha: 514310f1407425cd
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: autre
prerequis: [aucun]
cout: freemium
maturite: éprouvé
gouvernance: entreprise
alertes: []
verdict: ignorer
---

# vaadin/flow

> **Framework web Java** côté serveur, pour construire des interfaces sans écrire de JavaScript client.

## Le problème
Une équipe Java qui veut une interface web doit sinon maintenir un second langage, un front séparé et une API entre les deux.

## Ce que ça fait vraiment
`flow-server` porte le modèle de composants côté serveur et `flow-client` le moteur navigateur. Des modules intègrent Spring, Quarkus et CDI, d'autres gèrent le build du frontend et le serveur de développement.

## Comment c'est branché
```mermaid
flowchart TD
  HTML["flow-html-components"] --> SRV["flow-server"]
  DATA["flow-data"] --> SRV
  SRV <--> CLI["flow-client"]
  SPR["vaadin-spring"] --> SRV
  QRK["vaadin-quarkus"] --> SRV
  PLG["flow-plugins"] --> BT["flow-build-tools"]
  BT --> SRV
```

## Essayer
Aucune commande documentée dans le README ; il renvoie à la documentation officielle.

## Coût et pièges
Apache-2.0, mais les anciennes branches LTS sont sous support commercial. Java 21 et Spring Boot 4 pour la série 25. Environ 1 400 issues ouvertes.

## Ce que ce n'est pas
Ce n'est pas un outil de tableaux de bord data prêt à l'emploi, ni Hilla, dont les tickets sont suivis dans un autre dépôt.

## Alternatives
- vaadin/hilla : autre approche de l'écosystème Vaadin, avec son propre dépôt.

## Pour toi
À ignorer pour un profil data ou ML : c'est du développement web Java ; des outils Python conviennent mieux à une démo de modèle.

