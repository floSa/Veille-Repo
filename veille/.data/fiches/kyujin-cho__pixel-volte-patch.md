---
schema: 1
depot: kyujin-cho/pixel-volte-patch
source_readme_sha: 1a47dc4e766714a2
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

# kyujin-cho/pixel-volte-patch

> **Application Android** qui active la VoLTE sur des Pixel Tensor, surtout chez LG U+ en Corée.

## Le problème
LG U+ ne provisionne pas la configuration VoLTE sur les Pixel importés, qui la supportent pourtant.
Sans cela, l'IMS reste désactivé sur l'appareil.

## Ce que ça fait vraiment
Force la configuration opérateur via l'API interne `overrideConfig()`, sans root ni bootloader modifié.
Passe par Shizuku, démarré en ADB, pour atteindre les API système.
`Moder` et `OverrideSet` préparent les valeurs, un service privilégié les applique.
Un module de diagnostics produit des rapports de plantage aux identifiants masqués.

## Comment c'est branché
```mermaid
flowchart TD
  home["HomeActivity.kt"] --> pages["pages/"]
  pages --> moder["Moder.kt"]
  moder --> ovr["OverrideSet.kt"]
  moder --> psc["PrivilegedServiceClient.kt"]
  psc --> aidl["IPrivilegedService.aidl"]
  aidl --> ps["PrivilegedService.kt"]
  ps --> brk["BrokerRunner.kt"]
```

## Essayer
```bash
adb shell sh /sdcard/Android/data/moe.shizuku.privileged.api/start.sh
```

## Coût et pièges
Pixel Tensor sous Android 11 ou plus, un ordinateur avec Android Platform Tools et l'application Shizuku.
Depuis Android 16 QPR2 Beta 3, le réglage peut disparaître au redémarrage ; il est à refaire après chaque mise à jour système.

## Ce que ce n'est pas
Pas un déblocage universel : le README limite le support à LG U+ et ses opérateurs virtuels.
D'autres opérateurs sont seulement signalés par la communauté, sans test de l'auteur.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
Ignorer, sauf si tu as un Pixel Tensor sur LG U+ : le besoin est très local et hors data.

