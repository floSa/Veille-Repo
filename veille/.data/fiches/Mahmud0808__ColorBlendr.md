---
schema: 1
depot: Mahmud0808/ColorBlendr
source_readme_sha: 82cfe79f53f545c5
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

# Mahmud0808/ColorBlendr

> **Application Android** qui modifie les couleurs Material You, avec root, Shizuku ou ADB.

## Le problème
Android tire ses couleurs du fond d'écran et laisse peu de réglages.

## Ce que ça fait vraiment
Génère des palettes depuis le fond d'écran ou une couleur choisie, avec curseurs de saturation et de luminosité.
Surcharge manuelle des nuances, sauvegarde, thèmes partagés et pilotage par Tasker.

## Comment c'est branché
```mermaid
flowchart TD
  A["app/src"] --> M["materialcolorutilities"]
  A --> P["colorpickerdialog"]
  A --> L["libadb"]
  A --> S["systemstubs"]
  G["app/build.gradle.kts"] --> A
```

## Essayer
Aucune commande d'installation documentée : installer l'APK, accorder les permissions, choisir le mode.
La suppression d'un profil Dual Messenger citée dans la FAQ passe par :
```bash
adb shell pm list users
```

## Coût et pièges
Android 12+ ; sans root les réglages sont limités.
Sur OneUI, les applications système Samsung ne changent pas.

## Ce que ce n'est pas
Ce n'est pas un lanceur ni un pack d'icônes.

## Alternatives
Aucune nommée dans le README.

## Pour toi
À ignorer : personnalisation de téléphone, sans lien avec la data ou l'IA.

