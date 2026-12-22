---
schema: 1
depot: RikkaApps/Shizuku-API
source_readme_sha: 8f497bef0915abac
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: autre
prerequis: [service tiers]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: []
verdict: ignorer
---

# RikkaApps/Shizuku-API

> **API Android pour exécuter du code avec les droits shell ou root via Shizuku.**

## Le problème
Certaines opérations Android exigent des droits que l'application n'a pas.
Lancer des commandes texte est fragile.

## Ce que ça fait vraiment
L'application obtient un Binder auprès de Shizuku ou Sui, puis demande l'autorisation à l'utilisateur.
Elle relaie des appels système ou lance un UserService en Java ou natif.
Les droits sont ceux d'ADB ou de root selon le démarrage.

## Comment c'est branché
```mermaid
flowchart TD
  aidl["aidl/"] --> api["api/ : Shizuku"]
  sh["shared/"] --> api
  aidl --> srv["server-shared/"]
  api --> prov["provider/"]
  prov --> demo["demo/"]
  aidl --> rish["rish/"]
```

## Essayer
Aucune commande documentée : ajouter la dépendance Gradle `dev.rikka.shizuku:api`.

## Coût et pièges
L'utilisateur doit installer Shizuku ou Sui ; sans root, il faut relancer Shizuku par adb à chaque démarrage.
Le mainteneur prévient qu'il faut savoir lire le code source d'Android.

## Ce que ce n'est pas
Ce n'est pas un moyen d'obtenir root.
Les droits ADB sont nettement inférieurs à ceux de root.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À ignorer : utile au seul développeur Android avancé, hors data / IA.

