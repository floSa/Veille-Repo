---
schema: 1
depot: microg/GmsCore
source_readme_sha: 8ca064d743ebccda
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: []
verdict: ignorer
---

# microg/GmsCore

> **Réimplémentation libre** des Google Play Services pour Android sans les services Google.

## Le problème
Des applications refusent de fonctionner sans Play Services sur des systèmes dégooglisés.

## Ce que ça fait vraiment
Il expose les API attendues et route les requêtes vers des services dédiés.
Authentification, localisation, Cast, FIDO et notifications de proximité sont présents dans l'arbre.

## Comment c'est branché
```mermaid
flowchart TD
  APP["Application"] --> BASE["BaseService.java"]
  BASE --> REG["GmsService.java"]
  BASE --> CHK["PackageUtils.java"]
  APP --> LOC["GoogleLocationManagerService.kt"]
  APP --> FIDO["Fido2AppService.kt"]
  APP --> AUTH["FirebaseAuthService.kt"]
```

## Essayer
Aucune commande documentée : le wiki contient téléchargements et instructions.

## Coût et pièges
Gratuit. L'installation dépend du système Android utilisé ; détails dans le wiki.

## Ce que ce n'est pas
La compatibilité avec toutes les applications n'est pas promise.
Ce n'est pas un système Android complet.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
Ignorer : sujet Android système, sans lien avec la data, l'IA ou le MLOps.

