---
schema: 1
depot: raysan5/raygui
source_readme_sha: cc85716c4f826227
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: compilation
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: une personne
alertes: [mainteneur unique]
verdict: ignorer
---

# raysan5/raygui

> **Interface graphique en mode immédiat** en un seul fichier C, pour créer des outils avec raylib.

## Le problème
Ajouter quelques boutons à un outil C ne justifie pas une grosse bibliothèque d'interface.

## Ce que ça fait vraiment
Plus de 25 contrôles dans `raygui.h`, sans état conservé.
Styles chargeables à l'exécution, pack d'icônes 1 bit intégré.
Adaptable à d'autres moteurs en mode autonome.

## Comment c'est branché
```mermaid
flowchart TD
  icons["raygui_icons.h"] --> rg["src/raygui.h"]
  styles["styles"] --> rg
  rg --> suite["controls_test_suite"]
  rg --> sel["style_selector"]
  rg --> alone["standalone"]
```

## Essayer
```bash
mv src/raygui.h src/raygui.c
gcc -o raygui.so src/raygui.c -shared -fpic -DRAYGUI_IMPLEMENTATION -lraylib -lGL -lm -lpthread -ldl -lrt -lX11
mv src/raygui.c src/raygui.h
```

## Coût et pièges
Gratuit, Zlib. La version 5.0 casse l'API ; la branche master suit celle de raylib.

## Ce que ce n'est pas
Ce n'est pas un framework d'application ni une interface web.

## Alternatives
Aucune nommée dans le README.

## Pour toi
À ignorer : outil C pour jeux et utilitaires graphiques, loin d'une pile Python.

