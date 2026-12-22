---
schema: 1
depot: bdth-7777777/OLED_UI
source_readme_sha: dc84a5de611741c0
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: compilation
prerequis: [aucun]
cout: gratuit
maturite: expérimental
gouvernance: une personne
alertes: [mainteneur unique]
verdict: ignorer
---

# bdth-7777777/OLED_UI

> **Bibliothèque C** de menus animés pour écrans OLED sur microcontrôleurs, documentée en chinois.

## Le problème
Construire des menus fluides sur un petit écran demande beaucoup de code graphique répétitif.

## Ce que ça fait vraiment
Fournit menus en liste ou en icônes, fenêtres et animations, pilotés par quatre touches et un encodeur facultatif.
N'utilise pas U8G2 et se porte en adaptant GPIO, touches et délais.
L'auteur annonce plus de 80 Hz sur STM32F103 pour un écran 128x128.

## Comment c'est branché
```mermaid
flowchart TD
  HAL["OLED_UI_Core/HAL"] --> STM["STM32G031"]
  HAL --> M07["MSPM0G3507"]
  HAL --> M19["MSPM0G3519"]
  F["STM32F103 zip"] --> STM
  RD["README.md"] --> HAL
```

## Essayer
Aucune commande documentée : on copie les fichiers dans son projet puis on appelle `OLED_UI_Init` et `OLED_UI_MainLoop`.

## Coût et pièges
Demande un microcontrôleur et un écran pris en charge ; seuls quelques modèles ont un exemple. Ajuster la macro d'encodage pour l'UTF-8.

## Ce que ce n'est pas
Pas un produit fini : l'auteur annonce des bugs sur ESP32 et une refonte. La compatibilité annoncée dépasse les exemples disponibles.

## Alternatives
- U8G2 : bibliothèque graphique que le projet a choisi de ne pas utiliser.

## Pour toi
Ignorer : électronique embarquée, hors data et IA.

