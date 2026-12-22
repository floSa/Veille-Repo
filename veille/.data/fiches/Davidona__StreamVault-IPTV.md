---
schema: 1
depot: Davidona/StreamVault-IPTV
source_readme_sha: 52794dc71d51653e
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [service tiers]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [licence à vérifier, mainteneur unique]
verdict: ignorer
---

# Davidona/StreamVault-IPTV

> Lecteur multimédia pour Android TV, pour qui possède déjà des listes ou abonnements IPTV.

## Le problème
Les applications IPTV génériques se manipulent mal à la télécommande et gèrent mal les grosses listes.

## Ce que ça fait vraiment
Elle lit des sources M3U, Xtream Codes, Stalker et Jellyfin, plus des modules compatibles Stremio. Direct, films, séries, guide des programmes, enregistrement, vue multiple, contrôle parental, sauvegardes et synchronisation Trakt. Des plugins APK peuvent l'étendre.

## Comment c'est branché
```mermaid
flowchart TD
  NAV["AppNavHost.kt"] --> BROWSE["SearchScreen.kt"]
  SETUP["configuration des sources"] --> API["API des fournisseurs"]
  BROWSE --> ROUTE["routage de lecture"]
  ROUTE --> COORD["PlayerEngineCoordinator"]
  COORD --> PLAYER["Media3PlayerEngine"]
  BACKUP["BackupManager.kt"] --> DRIVE["Google Drive"]
```

## Essayer
```bash
./gradlew assembleDebug
./gradlew testDebugUnitTest
```

## Coût et pièges
Gratuit, mais les contenus viennent de tes fournisseurs. Les sauvegardes exportées contiennent les mots de passe en clair. La compilation demande Android Studio et un JDK 17.

## Ce que ce n'est pas
Ce n'est pas un fournisseur de contenus. L'usage est limité aux flux que tu as le droit de regarder.

## Alternatives
Aucune nommée dans le README.

## Pour toi
À ignorer : application de salon, sans apport pour un travail data ou IA.

