---
schema: 1
depot: wxxsfxyzm/InstallerX-Revived
source_readme_sha: fab3f9fcda1567ae
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [licence copyleft]
verdict: ignorer
---

# wxxsfxyzm/InstallerX-Revived

> **Installateur de paquets Android de remplacement, avec profils et modes privilégiés.**

## Le problème
L'installateur système gère mal les formats découpés et offre peu de contrôle.

## Ce que ça fait vraiment
Installe APK, APKS, APKM, XAPK et archives ZIP, par lots.
S'appuie sur Root, Shizuku ou Dhizuku pour les opérations privilégiées.
Applique des profils, des listes noires et des contrôles de signature.

## Comment c'est branché
```mermaid
flowchart TD
  APP["app/src"] --> HID["hidden-api"]
  APP --> PROC["app-process"]
  APP --> SCH["app/schemas"]
  BP["baselineprofile"] --> APP
  PLUG["build-plugins"] --> APP
```

## Essayer
```bash
./gradlew assembleUnstableDebug
```

## Coût et pièges
Gratuit sous GPL-3.0. Compiler demande le JDK 25 et un jeton GitHub Packages.
Certaines fonctions exigent Root ou Shizuku ; les ROM constructeurs peuvent bloquer.

## Ce que ce n'est pas
Pas une boutique d'applications.
Remplacer l'installateur système est une manipulation à haut risque.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À ignorer : outil Android pour utilisateurs avancés, hors de ton domaine.

