---
schema: 1
depot: Saffsanity/sill
source_readme_sha: f8d871c0fb3810e1
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [mainteneur unique]
verdict: ignorer
---

# Saffsanity/sill

> **Affiche une fenêtre** du Mac sur iPhone ou iPad, avec saisie au doigt ou Pencil.

## Le problème
Utiliser une application de son Mac depuis un téléphone passe souvent par un compte et un serveur tiers.

## Ce que ça fait vraiment
Capture une fenêtre avec ScreenCaptureKit, l'encode en HEVC et l'envoie en TLS 1.3 à l'appareil.
Renvoie touches, clics et défilements, avec presse-papiers texte et son en bêta.
Fonctionne en réseau local, USB, Wi-Fi direct ou VPN, sans compte.
Appairage par code à usage unique.

## Comment c'est branché
```mermaid
flowchart TD
  MB["SillMenuBar"] --> HOST["SillHost capture et encodage"]
  HOST --> PROTO["StreamProtocol"]
  PROTO --> IOS["iOSClient"]
  IOS -->|"saisie"| PROTO
  TESTS["Tests/checks"] --> HOST
  SC["Scripts"] --> HOST
```

## Essayer
```bash
brew install --cask saffsanity/sill/sill
Scripts/make-app.sh --install --open
```

## Coût et pièges
macOS 14 ou plus, iOS 17 ou plus. Demande l'enregistrement d'écran et l'accessibilité. L'écran virtuel repose sur une API macOS privée. `swift run SillHost` sans `--pairing` n'a ni appairage ni chiffrement.

## Ce que ce n'est pas
Ce n'est pas un bureau à distance multi-fenêtres : une fenêtre ou le bureau à la fois. Le Mac doit rester allumé et ouvert.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À ignorer pour la data : confort personnel Apple, utile éventuellement pour suivre un entraînement depuis le canapé.

