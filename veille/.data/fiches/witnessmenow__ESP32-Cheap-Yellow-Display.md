---
schema: 1
depot: witnessmenow/ESP32-Cheap-Yellow-Display
source_readme_sha: 82012fc211835726
ecrite_le: 2026-12-22
nature: doc
deploiement: rien à installer
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: une personne
alertes: []
verdict: ignorer
---

# witnessmenow/ESP32-Cheap-Yellow-Display

> **Documentation et exemples** pour une carte ESP32 bon marché à écran tactile.

## Le problème
La carte se vend avec un support logiciel pauvre, réduit à une archive sur un site quelconque.

## Ce que ça fait vraiment
Guide la mise en route, décrit les broches et le dépannage.
`User_Setup.h` règle la bibliothèque d'affichage.
Exemples en Arduino, ESP-IDF, ESPHome, Rust et LVGL.

## Comment c'est branché
```mermaid
flowchart TD
  RD["README.md"] --> SETUP["SETUP.md"]
  SETUP --> US["User_Setup.h"]
  SETUP --> PINS["PINS.md"]
  US --> BAS["1-HelloWorld"]
  BAS --> PRJ["RollingClock.ino"]
  RD --> ESPH["ESPHome"]
```

## Essayer
Aucune commande documentée dans le README ; la mise en route est dans la page de configuration.

## Coût et pièges
Environ 15 dollars la carte. Certains liens d'achat sont affiliés. Vérifier qu'on a bien la version 2,8 pouces.

## Ce que ce n'est pas
Pas un produit ni une bibliothèque : c'est du support communautaire autour d'un matériel tiers.

## Alternatives
Aucune nommée pour cette carte ; l'auteur cite son ancien ESP32 Trinity, destiné aux matrices LED.

## Pour toi
Bricolage électronique ; à retenir seulement pour un afficheur de métriques maison.

