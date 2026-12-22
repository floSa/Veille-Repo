---
schema: 1
depot: spring-projects/spring-boot
source_readme_sha: 05a1bce942de45a7
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: entreprise
alertes: []
verdict: ignorer
---

# spring-projects/spring-boot

> **Framework Java** pour créer des applications et services Spring autonomes avec peu de configuration.

## Le problème
Configurer Spring à la main demande beaucoup de XML et de choix avant la première requête servie.

## Ce que ça fait vraiment
Il applique des réglages par défaut et fournit serveurs embarqués, sécurité, métriques, contrôles de santé et configuration externalisée.
L'application se lance avec `java -jar` ou en WAR.
Des plugins Maven et Gradle construisent les archives et les images.

## Comment c'est branché
```mermaid
flowchart TD
  dev(("Developer")) --> app["Boot application"]
  app --> auto["Auto-configuration"]
  app --> server["Embedded servers"]
  app --> actuator["Management services"]
  maven["RepackageMojo.java"] --> archive["BootArchive.java"]
  app --> archive
```

## Essayer
```bash
./gradlew publishToMavenLocal
./gradlew build
```
Ces commandes compilent le framework lui-même, ce qui n'est pas nécessaire pour l'utiliser.

## Coût et pièges
Gratuit sous Apache-2.0. C'est du Java : la compilation depuis les sources demande le JDK 25.

## Ce que ce n'est pas
Pas un outil Python ni un serveur de modèles. Aucune génération de code n'est faite.

## Alternatives
Aucun dépôt alternatif nommé dans le README.

## Pour toi
Hors de ton écosystème Python : ne le regarde que si une équipe Java doit consommer ou héberger tes modèles.

