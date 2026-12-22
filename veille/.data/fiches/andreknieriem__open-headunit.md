---
schema: 1
depot: andreknieriem/open-headunit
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

# andreknieriem/open-headunit

> Application Android qui transforme une tablette en récepteur Android Auto pour véhicule.

## Le problème
Un véhicule sans écran compatible ne peut pas afficher Android Auto.

## Ce que ça fait vraiment
Reçoit la projection en USB ou sans fil (Wi-Fi Direct, point d'accès, serveur développeur).
Décode vidéo et audio, renvoie le tactile, la position GPS et le micro.
Propose une commande par intent pour l'automatisation.

## Comment c'est branché
```mermaid
flowchart TD
  MA["MainActivity.kt"] --> CM["CommManager.kt"]
  CM --> USB["UsbLauncherManager.kt"]
  CM --> WIFI["WifiLauncherManager.kt"]
  USB --> SVC["AapService.kt"]
  WIFI --> SVC
  SVC --> VID["VideoDecoder.kt"]
  SVC --> AUD["AudioDecoder.kt"]
```

## Essayer
```bash
adb shell am start -a android.intent.action.VIEW -d "headunit://connect?ip=192.168.1.25"
```

## Coût et pièges
Gratuit. Android Auto 17.4 et plus bloque les anciens déclencheurs sans fil ; des contournements existent, dont un avec root.
Certaines options passent par Shizuku.

## Ce que ce n'est pas
Pas Android Auto lui-même : un téléphone qui l'exécute reste nécessaire.
La compatibilité varie selon l'appareil et la version.

## Alternatives
mikereidis/headunit, le projet d'origine que celui-ci reprend.

## Pour toi
À ignorer : équipement automobile, sans apport pour la data ou l'IA.

