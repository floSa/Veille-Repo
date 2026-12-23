---
schema: 1
depot: sam1am/anyapk
source_readme_sha: f757bf0acb18672c
ecrite_le: 2026-12-23
nature: app
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [licence non déclarée]
verdict: ignorer
---

# sam1am/anyapk

> **Installateur Android** passant par l'ADB sans fil local, pour les propriétaires qui installent leurs APK.

## Le problème
La vérification des développeurs imposée par Google complique l'installation d'applications hors des circuits approuvés. Passer par ADB demande habituellement un ordinateur.

## Ce que ça fait vraiment
L'application s'appaire au débogage sans fil du téléphone lui-même, avec un code à six chiffres saisi depuis une notification.
Elle installe ensuite les fichiers `.apk`, `.apks`, `.apkm` et `.xapk`, fichiers `.obb` compris, en une session.
Elle se propose comme gestionnaire d'APK depuis tout explorateur de fichiers et peut se mettre à jour depuis les releases GitHub. Aucun root n'est requis.

## Comment c'est branché
```mermaid
flowchart TD
  U["Propriétaire de l'appareil"] --> M["MainActivity.kt"]
  U --> I["InstallActivity.kt"]
  M --> P["PairingInputService.kt"]
  P --> D["AdbMdns.kt"]
  P --> A["AdbInstaller.kt"]
  I --> B["PackageBundle.kt"]
  I --> A
  M --> C["UpdateChecker.kt"]
```

## Essayer
```bash
adb install anyapk-<version>-arm64-v8a.apk
```
On peut aussi ouvrir directement l'APK téléchargé depuis les releases.

## Coût et pièges
Android 11 minimum. Les options développeur et le débogage sans fil doivent être activés, et ce dernier se coupe à chaque redémarrage.
Aucune licence déclarée : la réutilisation du code n'est pas autorisée par défaut.

## Ce que ce n'est pas
Pas un magasin d'applications ni un antivirus : rien ne vérifie la provenance des APK installés.
Laisser le débogage activé élargit la surface d'attaque du téléphone.

## Alternatives
Aucun autre dépôt n'est proposé dans le README comme alternative.

## Pour toi
À ignorer : c'est un confort Android personnel, sans usage en data ou MLOps, et sans licence pour en réutiliser le code.

