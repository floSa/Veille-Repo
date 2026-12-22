---
schema: 1
depot: googlesamples/unity-jar-resolver
source_readme_sha: 198b9990e1f878d5
ecrite_le: 2026-12-22
nature: extension
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: entreprise
alertes: [archivé, licence à vérifier, télémétrie]
verdict: ignorer
---

# googlesamples/unity-jar-resolver

> **Plugin Unity résolvant les dépendances natives** Android et iOS, désormais archivé par Google.

## Le problème
Des plugins Unity qui réclament des bibliothèques natives en versions différentes entrent en conflit à la compilation.

## Ce que ça fait vraiment
Lit des fichiers XML de dépendances, télécharge les bibliothèques Android via Gradle, gère CocoaPods et paquets Swift sur iOS, ajoute des registres au Package Manager et nettoie les anciennes versions de plugins.

## Comment c'est branché
```mermaid
flowchart TD
  VH["VersionHandler.cs"] --> VI["VersionHandlerImpl.cs"]
  VI --> X["XmlUtilities.cs"]
  X --> G["GradleResolver.cs"]
  X --> IO["IOSResolver.cs"]
  G --> DEP["Dependency.cs"]
  PM["PackageManagerResolver.cs"] --> VI
```

## Essayer
```shell
openupm add com.google.external-dependency-manager
```

## Coût et pièges
Gratuit. Archivé : plus de correctifs. Rapport d'usage activable dans les réglages. Les copies embarquées dans d'autres plugins créent des conflits.

## Ce que ce n'est pas
Pas la voie conseillée : Google renvoie vers le paquet officiel d'Unity, disponible à partir de Unity 2022.3 avec le même format XML.

## Alternatives
- External Dependency Manager de Unity : le successeur officiel recommandé par le README.

## Pour toi
Ignorer : outil de développement de jeux mobiles, archivé.

