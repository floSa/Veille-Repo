---
schema: 1
depot: lingyired/status-trio
source_readme_sha: 7652dd03ab89d9f4
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [mainteneur unique, télémétrie]
verdict: ignorer
---

# lingyired/status-trio

> **Application macOS** réunissant Wi-Fi, batterie et volume en une icône, pour utilisateurs Mac.

## Le problème
La barre des menus se remplit d'icônes séparées pour des informations consultées ensemble.

## Ce que ça fait vraiment
Affiche une icône combinée dans la barre des menus ou le Dock, avec panneaux Wi-Fi, Bluetooth, batterie et audio.
Jusqu'à 20 instances texte ou anneau (débit, puissance, CPU, mémoire).
Mises à jour signées par Sparkle ; douze langues.

## Comment c'est branché
```mermaid
flowchart TD
  CORE["StatusTrioCore"] --> PRO["PowerHelperProtocol"]
  PRO --> HLP["StatusTrioPowerHelper"]
  CORE --> DDC["DDCPrivateAPI"]
  CORE --> AIR["AirPodsAudioContext"]
  SCR["scripts/build-app.sh"] --> PKG["Package.swift"]
  PKG --> CORE
```

## Essayer
```bash
brew install --cask status-trio
git clone https://github.com/lingyired/status-trio.git
cd status-trio
swift run StatusTrio
```

## Coût et pièges
Gratuit, Apache-2.0. Compiler exige Swift 6 et le SDK macOS 26 ; statistiques anonymes facultatives, désactivées à la mise à jour.
La limite de charge utilise une interface privée d'Apple.

## Ce que ce n'est pas
Pas un gestionnaire de réseaux : changer de Wi-Fi renvoie aux Réglages Système.
La validation sur macOS Ventura reste à faire.

## Alternatives
Aucune nommée dans le README.

## Pour toi
À ignorer pour la data : un confort d'interface Mac, utile seulement si tu veux surveiller CPU et mémoire d'un coup d'oeil.

