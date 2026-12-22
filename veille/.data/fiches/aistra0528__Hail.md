---
schema: 1
depot: aistra0528/Hail
source_readme_sha: d9670e46abc02f84
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: une personne
alertes: [licence copyleft]
verdict: ignorer
---

# aistra0528/Hail

> **Une application Android qui gèle** les applications inutilisées, pour économiser mémoire et batterie.

## Le problème
Des applications rarement utilisées tournent en arrière-plan.
Les désactiver à la main est fastidieux et pas toujours possible.

## Ce que ça fait vraiment
Désactive, masque ou suspend des applications à la demande.
Fonctionne selon les privilèges : root, Shizuku, propriétaire d'appareil, application système, entre autres.
Une API par intents et `hail://` permet d'automatiser gel et dégel.

## Comment c'est branché
Schéma simplifié d'après la fiche et l'arborescence.
```mermaid
flowchart TD
  set["settings.gradle.kts"] --> ab["app/build.gradle.kts"]
  lv["gradle/libs.versions.toml"] --> ab
  ab --> src["app/src"]
  pg["app/proguard-rules.pro"] --> src
  fl["fastlane/metadata"] --> store["magasins"]
  src --> fl
```

## Essayer
```bash
adb shell dpm set-device-owner com.aistra.hail/.receiver.DeviceAdminReceiver
adb shell pm unsuspend com.package.name
```

## Coût et pièges
Gratuit ; il faut un mode privilégié. Le propriétaire d'appareil doit être retiré avant désinstallation, et une application gelée se dégèle par le même mode.
La suspension n'empêche pas l'exécution en arrière-plan.

## Ce que ce n'est pas
Ce n'est pas un outil de désinstallation ni un antivirus.
Sans privilège, il ne peut rien geler.

## Alternatives
Aucune alternative nommée ; Shizuku et Island sont des modes de travail, pas des remplaçants.

## Pour toi
À ignorer : réglage de téléphone, hors du champ data et IA.

