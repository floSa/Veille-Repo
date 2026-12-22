---
schema: 1
depot: RikkaApps/Shizuku
source_readme_sha: 36a4b42e7ea8d115
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: [dernier commit ancien]
verdict: ignorer
---

# RikkaApps/Shizuku

> **Passerelle Android** donnant aux applications l'accès aux API système via ADB ou root.

## Le problème
Lancer des commandes `su` depuis une application est lent, fragile et exige le root.

## Ce que ça fait vraiment
L'utilisateur démarre un serveur avec root ou ADB.
Les applications autorisées reçoivent un Binder et leurs appels sont relayés au serveur système.
Un gestionnaire contrôle les permissions.

## Comment c'est branché
```mermaid
flowchart TD
  UI["HomeActivity.kt"] --> S["StarterActivity.kt"]
  S --> L["ServiceStarter.java"]
  L --> SV["ShizukuService.java"]
  APP["application cliente"] --> SV
  SV --> SYS["system server"]
  SV --> CF["ShizukuConfigManager.java"]
```

## Essayer
```bash
git clone --recurse-submodules
gradle :manager:assembleDebug
```

## Coût et pièges
Les permissions ADB sont limitées et varient selon la version d'Android. N'autoriser que des applications de confiance. Dernier push en juin 2025.

## Ce que ce n'est pas
Pas un outil de root. Les API cachées changent selon les versions d'Android et sont restreintes depuis Android 9.

## Alternatives
Shizuku-API : dépôt compagnon pour l'intégrer, pas un concurrent.

## Pour toi
Ignorer : infrastructure pour développeurs Android, hors de ton domaine.

