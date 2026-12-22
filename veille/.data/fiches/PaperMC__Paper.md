---
schema: 1
depot: PaperMC/Paper
source_readme_sha: 33bdf44bc7c35fec
ecrite_le: 2026-12-22
nature: service
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: [licence à vérifier]
verdict: ignorer
---

# PaperMC/Paper

> **Serveur Minecraft** performant avec API de plugins, pour administrateurs et développeurs Java.

## Le problème
Le serveur d'origine présente des incohérences de jeu et de mécaniques.
Étendre son comportement demande une API de plugins stable.

## Ce que ça fait vraiment
On télécharge le jar Paperclip et on le lance comme un jar ordinaire.
Les plugins sont découverts, chargés et activés par le gestionnaire de plugins, avec leur classloader.
L'API publie des événements, dont la recherche de profils, et le serveur inclut un anti-xray.
Elle est distribuée via Maven ou Gradle pour compiler les plugins.

## Comment c'est branché
```mermaid
flowchart TD
  DEV["Développeur de plugin"] --> API["Server.java"]
  API --> PM["SimplePluginManager"]
  PM --> PS["ServerPluginProviderStorage"]
  PM --> JP["JavaPlugin"]
  JP --> CL["PluginClassLoader"]
  SRV["paper-server"] --> AX["antixray"]
```

## Essayer
```bash
./gradlew applyPatches
./gradlew createPaperclipJar
./gradlew tasks
```

## Coût et pièges
Gratuit. La compilation exige le JDK 25 et une connexion internet.
Les versions 1.21.3 et antérieures sont dans un dépôt d'archive.

## Ce que ce n'est pas
Pas un jeu autonome : c'est un serveur pour Minecraft.
La licence n'est pas identifiée par GitHub, à lire avant toute redistribution.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À ignorer, car un serveur de jeu n'a aucun usage en data, IA ou MLOps.

