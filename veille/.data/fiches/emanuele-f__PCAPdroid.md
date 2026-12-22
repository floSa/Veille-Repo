---
schema: 1
depot: emanuele-f/PCAPdroid
source_readme_sha: d5a2360b6fd6b902
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [aucun]
cout: freemium
maturite: éprouvé
gouvernance: une personne
alertes: [licence copyleft]
verdict: surveiller
---

# emanuele-f/PCAPdroid

> **Application Android** qui capture et analyse le trafic des autres applications, sans root.

## Le problème
Sans root, on ne voit pas ce que les applications d'un téléphone envoient sur le réseau, ni vers quels serveurs.

## Ce que ça fait vraiment
Simule un VPN local : les données restent sur l'appareil.
Journalise les connexions par application, avec DNS, TLS et HTTP, pays et ASN.
Exporte en PCAP ou vers Wireshark, déchiffre le TLS et exporte les requêtes en HAR.
Le pare-feu, la détection de maliciels et le format PCAPng sont payants.

## Comment c'est branché
```mermaid
flowchart TD
  AB["app/build.gradle"] --> SRC["app/src Java et JNI"]
  SRC --> PCAP["submodules/libpcap"]
  SRC --> NDPI["submodules/nDPI"]
  SRC --> MM["MaxMind-DB-Reader-java"]
  MITM["tools/pcapdroid_mitm.py"] --> SRC
```

## Essayer
```bash
git submodule update --init
```
L'application s'installe depuis F-Droid ou les magasins.

## Coût et pièges
Gratuit, avec des fonctions payantes. Le déchiffrement TLS s'appuie sur mitmproxy et ne fonctionne pas avec toutes les applications. La construction demande Android Studio, le NDK et CMake 3.22.1.

## Ce que ce n'est pas
Ce n'est pas un VPN d'anonymisation : aucun serveur distant n'est utilisé. Capturer le trafic d'autrui sans accord peut être illégal.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
Pratique pour vérifier ce qu'envoie une application mobile ou déboguer un appel à une API de modèle, mais hors de ton coeur de métier.

