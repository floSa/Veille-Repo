---
schema: 1
depot: andreknieriem/headunit-revived
source_readme_sha: 495a494ed31ab1f3
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: communauté
alertes: [licence copyleft]
verdict: ignorer
---

# andreknieriem/headunit-revived

> **Application Android** qui transforme une tablette ou un téléphone en récepteur Android Auto.

## Le problème
Les véhicules ou autoradios sans Android Auto ne peuvent pas afficher la projection du téléphone.

## Ce que ça fait vraiment
Connexion en USB ou sans fil : dongle, mode natif, serveur headunit ou Wireless Helper.
Le code principal est dans `app/src`, les interfaces partagées dans `contract`.
Gère les touches du véhicule, le mode nuit et plusieurs particularités d'autoradios FYT.
Connexion déclenchable par intent `headunit://`.

## Comment c'est branché
```mermaid
flowchart TD
  root["settings.gradle.kts"] --> appb["app/build.gradle.kts"]
  root --> cb["contract/build.gradle.kts"]
  appb --> src["app/src"]
  src --> csrc["contract/src"]
  cb --> csrc
  second["tools/second-screen"] --> src
```

## Essayer
```bash
adb shell am start -a android.intent.action.VIEW -d "headunit://connect?ip=192.168.1.25"
```

## Coût et pièges
Android Auto 17.4 et plus peut bloquer le sans fil classique ; le contournement exige le root sur le téléphone.
Certaines options demandent Shizuku, et le décodage h265 est défaillant sur certains appareils.

## Ce que ce n'est pas
Pas un produit Google ni garanti dans le temps : chaque mise à jour d'Android Auto peut casser un mode.
La version 4.0.0 est encore en alpha.

## Alternatives
- mikereidis/headunit : le projet d'origine, que celui-ci ravive.

## Pour toi
Ignorer pour le métier : un outil pour la voiture, sans rapport avec la data ou l'IA.

