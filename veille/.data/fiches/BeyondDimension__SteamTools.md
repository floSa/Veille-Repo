---
schema: 1
depot: BeyondDimension/SteamTools
source_readme_sha: 4520bc5e78c20a8f
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [compte à créer]
cout: gratuit
maturite: éprouvé
gouvernance: entreprise
alertes: [licence copyleft, dépend d'un SaaS]
verdict: ignorer
---

# BeyondDimension/SteamTools

> **Boîte à outils** pour joueurs Steam : comptes, bibliothèque, codes à deux facteurs et accès réseau.

## Le problème
Changer de compte, gérer la bibliothèque et les codes d'authentification passe par plusieurs outils.
L'accès à certains sites de jeux est lent.

## Ce que ça fait vraiment
Proxy inverse local basé sur YARP pour l'accès aux sites de jeux, avec injection de scripts.
Bascule entre comptes Steam, Epic et Uplay, gestion de la bibliothèque et des sauvegardes cloud.
Centralise les jetons TOTP et HOTP, simule des jeux en cours et débloque des succès.

## Comment c'est branché
```mermaid
flowchart TD
  U["MainView.axaml.cs"] --> A["AcceleratorPage"]
  A --> B["BackendAcceleratorServiceImpl"]
  B --> P["ReverseProxy/Program.cs"]
  P --> C["CertificateManagerImpl"]
  P --> S["ScriptManager.cs"]
  U --> T["Authenticator repository"]
```

## Essayer
Aucune commande documentée : installation par Steam, Microsoft Store ou les releases GitHub.

## Coût et pièges
Le proxy gère un certificat et intercepte le trafic ; les jetons d'authentification y sont aussi stockés.
Débloquer des succès ou simuler des jeux peut contrevenir aux règles de Steam. Steam requis pour l'essentiel.

## Ce que ce n'est pas
Pas un VPN ni un outil officiel Valve.
La récupération automatique de cartes est marquée en cours de développement.

## Alternatives
- ArchiSteamFarm : collecte de cartes, que le projet intégrait.

## Pour toi
À ignorer : outil de jeu, sans rapport avec data ou MLOps.

