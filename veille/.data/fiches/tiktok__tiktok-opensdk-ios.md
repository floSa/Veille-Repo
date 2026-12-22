---
schema: 1
depot: tiktok/tiktok-opensdk-ios
source_readme_sha: 497b31b6721feb12
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: autre
prerequis: [compte à créer, clé d'API]
cout: gratuit
maturite: utilisable
gouvernance: entreprise
alertes: [licence à vérifier, dernier commit ancien, dépend d'un SaaS]
verdict: ignorer
---

# tiktok/tiktok-opensdk-ios

> **SDK iOS officiel** pour se connecter avec TikTok et y partager images et vidéos.

## Le problème
Intégrer la connexion et le partage TikTok à la main impose de gérer URL, réponses et liens universels.
Le SDK l'encapsule.

## Ce que ça fait vraiment
Fournit trois bibliothèques Swift : Core, Auth et Share.
Core gère les URL et l'échange avec l'application TikTok.
Auth renvoie un code d'autorisation ; Share envoie des médias locaux.
S'installe par Swift Package Manager ou Cocoapods.

## Comment c'est branché
```mermaid
flowchart TD
  auth["TikTokOpenAuthSDK"] --> core["TikTokOpenSDKCore"]
  share["TikTokOpenShareSDK"] --> core
  login["LoginDemo"] --> auth
  sdemo["ShareDemo"] --> share
  pkg["Package.swift"] --> core
```

## Essayer
```bash
pod install --repo-update
```

## Coût et pièges
Compte développeur, validation de l'application, puis Client Key et Secret. iOS 12 minimum.
Les démos exigent un lien universel et un profil de provisionnement. Dernier push en 2024.

## Ce que ce n'est pas
Pas une API de données ni de publication côté serveur.
Pas utilisable sans l'approbation du portail TikTok.

## Alternatives
Aucune citée dans le README.

## Pour toi
Ignorer : SDK mobile de partage social, sans usage en data ou MLOps.

