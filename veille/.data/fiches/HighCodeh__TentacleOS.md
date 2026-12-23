---
schema: 1
depot: HighCodeh/TentacleOS
source_readme_sha: a5e643737d8759b1
ecrite_le: 2026-12-23
nature: app
deploiement: compilation
prerequis: [aucun]
cout: gratuit
maturite: expérimental
gouvernance: entreprise
alertes: [licence copyleft]
verdict: ignorer
---

# HighCodeh/TentacleOS

> **Firmware en bêta** pour la carte High Boy (ESP32-P4 et ESP32-C5), avec simulateur Linux.

## Le problème
Développer l'interface d'un appareil embarqué impose de flasher la carte à chaque essai.
La High Boy a aussi besoin d'un firmware structuré pour servir de base à des projets dérivés.

## Ce que ça fait vraiment
Organise le firmware en composants : pilotes, services, cœur et applications.
Fournit un simulateur natif qui lance l'interface LVGL, le stockage sur l'hôte et un pont SPI simulé.
Produit des captures d'écran sans affichage, utilisables en intégration continue.
Teste les écrans et les contrats simulés avec GoogleTest.

## Comment c'est branché
Schéma simplifié d'après la fiche, sans diagramme fourni.
```mermaid
flowchart TD
  A["main/main.c"] --> B["Applications"]
  B --> C["Core"]
  C --> D["Services"]
  D --> E["Drivers"]
  F["tools/hle (simulateur SDL2)"] --> B
  G["tools/hle/tests"] --> F
```

## Essayer
```bash
sudo apt install build-essential cmake git libsdl2-dev
cmake -S tools/hle -B build
cmake --build build --target hle_interactive -j
./build/hle_interactive
```

## Coût et pièges
Le simulateur demande Linux, CMake 3.16, un compilateur C11/C++17, SDL2 et un accès Internet à la première configuration.
La carte High Boy et ESP-IDF sont nécessaires pour la cible réelle.

## Ce que ce n'est pas
Ce n'est pas un firmware terminé : le README le dit incomplet.
Le simulateur ne couvre ni le Wi-Fi, ni le Bluetooth, ni la radio.

## Alternatives
Aucune nommée dans le README.

## Pour toi
À ignorer : firmware lié à un matériel précis, sans rapport avec la data, l'IA ou le MLOps.

