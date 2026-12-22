---
schema: 1
depot: apache/maven
source_readme_sha: 30774745b5fce44e
ecrite_le: 2026-12-22
nature: outil
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: fondation
alertes: []
verdict: ignorer
---

# apache/maven

> **Outil de build** et de gestion de projet Java fondé sur un fichier POM.

## Le problème
Sans lui, dépendances, compilation et rapports d'un projet Java se gèrent à la main.

## Ce que ça fait vraiment
Lit le modèle de projet (POM), résout les dépendances depuis des dépôts locaux et distants.
Exécute le build par des plugins, et gère aussi rapports et documentation.
La branche master prépare la 4.1.x.

## Comment c'est branché
```mermaid
flowchart TD
  cli["CLIManager.java"] --> ses["MavenSession.java"]
  cli --> plug["DefaultMavenPluginManager.java"]
  ses --> art["ArtifactResolver.java"]
  plug --> dep["DependencyResolver.java"]
  dep --> local["DefaultLocalRepositoryManager.java"]
  dep --> remote["RemoteRepository.java"]
```

## Essayer
Pour compiler Maven depuis les sources :
```bash
mvn -DdistributionTargetDir="$HOME/app/maven/apache-maven-4.1.x-SNAPSHOT" clean package
```

## Coût et pièges
Gratuit, Apache-2.0. La compilation demande Java 17 ou plus et Maven 3.9.0 ou plus.

## Ce que ce n'est pas
Ce n'est pas un outil pour les projets Python.
Le dépôt est le code de Maven, pas un guide d'utilisation.

## Alternatives
Aucune nommée dans le README.

## Pour toi
À ignorer comme sujet de veille : utile seulement si tu touches à une pile Java comme Spark, et tu l'aurais déjà.

