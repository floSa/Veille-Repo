---
schema: 1
depot: whale-Yd00/freeapp
source_readme_sha: 9650c5825f675210
ecrite_le: 2026-12-22
nature: app
deploiement: rien à installer
prerequis: [clé d'API]
cout: clé d'API à ta charge
maturite: expérimental
gouvernance: communauté
alertes: [licence copyleft]
verdict: ignorer
---

# whale-Yd00/freeapp

> **Application de compagnon IA** façon téléphone, locale d'abord, pour le jeu de rôle en chinois.

## Le problème
Une simple fenêtre de chat se prête mal à une relation longue avec un personnage.

## Ce que ça fait vraiment
Messagerie avec personnages, mémoire longue, groupes, fil social, forum, messages vocaux et autocollants. Les données restent dans IndexedDB ou le stockage de l'application. Aucun modèle n'est fourni : on branche une API compatible OpenAI, un modèle local, et au besoin ASR et TTS. Capacitor produit l'APK Android.

## Comment c'est branché
```mermaid
flowchart TD
  IDX["www/index.html"] --> SCR["www/script.js"]
  SCR --> PB["promptBuilder.js"]
  SCR --> MT["memoryTable.js"]
  SCR --> DM["dataMigrator.js"]
  SCR --> CAP["www/capacitor.js"]
  CAP --> NM["notificationManager.js"]
  CAP --> MA["MainActivity.java"]
```

## Essayer
```bash
git clone https://github.com/whale-Yd00/freeapp.git
cd freeapp
python -m http.server 8080
```

## Coût et pièges
API de modèle à votre charge. APK à construire avec Node, Android Studio et JDK 17. Les anciennes versions contenaient un script de statistiques Umami, retiré depuis.

## Ce que ce n'est pas
Ni un service hébergé ni un framework d'agents. Le stade annoncé est une bêta et des fonctions peuvent être instables.

## Alternatives
Aucune citée dans le README.

## Pour toi
À ignorer sauf pour étudier une mémoire de personnage côté client, car c'est un produit de divertissement.

