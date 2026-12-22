---
schema: 1
depot: permissionlesstech/bitchat-android
source_readme_sha: 60110a478e3cc2cc
ecrite_le: 2026-12-22
nature: app
deploiement: compilation
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: communauté
alertes: [licence copyleft]
verdict: ignorer
---

# permissionlesstech/bitchat-android

> **Messagerie Android pair à pair par maillage Bluetooth et relais Nostr, sans compte.**

## Le problème
Les messageries classiques demandent un compte, un numéro et un serveur central, et s'arrêtent sans Internet.

## Ce que ça fait vraiment
Relaie des messages en Bluetooth LE sur plusieurs sauts (7 au maximum), ou via des relais Nostr sur Internet.
Chiffre les messages privés du maillage avec le protocole Noise, propose Tor et un effacement d'urgence.
Compatible au niveau protocole avec la version iOS.

## Comment c'est branché
```mermaid
flowchart TD
  UI["ChatScreen"] --> VM["ChatViewModel"]
  VM --> CP["CommandProcessor"]
  CP --> MR["MessageRouter"]
  MR --> BLE["BluetoothMeshService"]
  VM --> NC["NostrClient"]
  NC --> Tor["TorManager"]
  CP --> ES["EncryptionService"]
```

## Essayer
```bash
git clone https://github.com/permissionlesstech/bitchat-android.git
cd bitchat-android
./gradlew assembleDebug
adb install -r app/build/outputs/apk/debug/app-debug.apk
```

## Coût et pièges
Compiler demande Android Studio et le SDK (API 26+). L'appli réclame Bluetooth, localisation et notifications.
Licence GPL-3.0.

## Ce que ce n'est pas
Pas une bibliothèque réutilisable : c'est une application complète.
Le comportement radio du maillage ne se teste que sur de vrais appareils.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À ignorer pour un profil data ou MLOps : intéressant comme étude de protocole hors ligne, mais sans usage dans un pipeline.

