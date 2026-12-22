---
schema: 1
depot: eugenp/tutorials
source_readme_sha: bf494f2493c01683
ecrite_le: 2026-12-22
nature: doc
deploiement: compilation
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: une personne
alertes: []
verdict: ignorer
---

# eugenp/tutorials

> **Collection de petits tutoriels** Java et Spring, pour développeurs de cet écosystème.

## Le problème
Trouver un exemple Java isolé et qui compile sur un point précis de Spring prend du temps.

## Ce que ça fait vraiment
De nombreux modules indépendants, chacun centré sur un sujet, surtout Spring, Boot et Security.
Des profils Maven les répartissent selon la version du JDK et le type de tests.
Un module porte sur Spring AI.

## Comment c'est branché
```mermaid
flowchart TD
  P["pom.xml"] --> C["core-java-modules"]
  P --> A["algorithms-modules"]
  P --> B["spring-boot-modules"]
  P --> D["persistence-modules"]
  P --> AI["spring-ai-modules"]
  J["Jenkinsfile"] --> P
```

## Essayer
```bash
mvn clean install -Pparents
mvn clean install
mvn spring-boot:run
```

## Coût et pièges
Java et Maven requis, avec plusieurs JDK selon les modules. Le clonage est lourd ; le README conseille d'agrandir le tampon git.

## Ce que ce n'est pas
Pas un cours progressif : les cours structurés sont des offres séparées mises en avant dans le README.

## Alternatives
Aucune nommée dans le README.

## Pour toi
Ignorer : écosystème Java et Spring, à ouvrir seulement si une intégration l'impose.

