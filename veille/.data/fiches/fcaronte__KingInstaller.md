---
schema: 1
depot: fcaronte/KingInstaller
source_readme_sha: 6465cb14b98b3e80
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [licence copyleft, mainteneur unique]
verdict: ignorer
---

# fcaronte/KingInstaller

> **Installateur d'APK** déclarant Google Play comme source, pour faire apparaître des applications dans Android Auto.

## Le problème
Android Auto masque les applications installées hors du Play Store.

## Ce que ça fait vraiment
Propose trois méthodes : installation classique, service distant Shizuku ou commande root.
Chacune vise à faire enregistrer `com.android.vending` comme installateur.
Inclut un outil de diagnostic et un partage de journal.

## Comment c'est branché
```mermaid
flowchart TD
  MA["MainActivity.kt"] --> IU["InstallationUtils.kt"]
  IU --> SZ["ShizukuUtils.kt"]
  IU --> RT["RootUtils.kt"]
  SZ --> US["MyUserService.kt"]
  US --> IR["InstallationResultReceiver.kt"]
  RT --> IR
  AM["AppManagerActivity.kt"] --> DG["DiagnosticsUtils.kt"]
```

## Essayer
Aucune commande dans le README. On choisit l'APK dans l'application et on appuie sur Installer.

## Coût et pièges
Sur Xiaomi, POCO et Redmi, seul le root fonctionne. Contourner les restrictions d'Android Auto expose à installer des applications non vérifiées.

## Ce que ce n'est pas
Pas un magasin d'applications. Ne garantit rien sur tous les appareils et ne lève pas les restrictions codées dans certaines applications.

## Alternatives
- Shizuku-Next : fork conseillé comme complément, avec démarrage sans Wi-Fi.

## Pour toi
Ignorer : bricolage Android pour la voiture, hors de ton domaine.

