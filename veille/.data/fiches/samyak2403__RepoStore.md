---
schema: 1
depot: samyak2403/RepoStore
source_readme_sha: 2a6016afe7f8d38a
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [mainteneur unique]
verdict: ignorer
---

# samyak2403/RepoStore

> **Magasin Android** qui installe et met à jour les APK publiés dans des releases GitHub.

## Le problème
Trouver les dépôts qui livrent un APK installable et suivre leurs mises à jour se fait à la main.

## Ce que ça fait vraiment
Interroge l'API de recherche GitHub et ne garde que les dépôts dont la dernière release contient un APK.
Télécharge, confie l'installation au système et signale les mises à jour.
Connexion GitHub facultative pour passer de 60 à 5 000 requêtes par heure.

## Comment c'est branché
```mermaid
flowchart TD
  SG["settings.gradle.kts"] --> AB["app/build.gradle.kts"]
  AB --> AS["app/src"]
  AS --> GS["GitCore/src API GitHub"]
  ENV[".env.example"] --> GS
  FM["fastlane/metadata"] --> RL["app/release"]
```

## Essayer
Aucune commande documentée : télécharger l'APK, ou renseigner `CLIENT_ID` dans `GitHubAuth.kt` pour la connexion GitHub.

## Coût et pièges
Android 8.0 minimum. Sans connexion, le quota GitHub s'épuise vite.
Le jeton est stocké dans les SharedPreferences.

## Ce que ce n'est pas
Ce n'est pas un catalogue vérifié : aucun APK n'est contrôlé, l'installation est à tes risques.

## Alternatives
Aucune citée dans le README.

## Pour toi
À ignorer, car c'est un client Android de distribution d'applications sans usage data ou IA.

