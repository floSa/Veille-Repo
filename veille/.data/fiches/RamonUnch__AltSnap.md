---
schema: 1
depot: RamonUnch/AltSnap
source_readme_sha: a3bd4702787a20c3
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: une personne
alertes: [licence copyleft, mainteneur unique]
verdict: ignorer
---

# RamonUnch/AltSnap

> **Utilitaire Windows** pour déplacer et redimensionner les fenêtres avec la touche Alt.

## Le problème
Sous Windows, il faut viser la barre de titre ou le bord précis d'une fenêtre pour la manipuler.

## Ce que ça fait vraiment
Alt et clic n'importe où dans la fenêtre la déplacent ou la redimensionnent.
Aimantation, zones d'ancrage, listes noires, réglages dans `AltSnap.ini`.
Fork d'AltDrag qui n'injecte rien dans les autres applications.

## Comment c'est branché
```mermaid
flowchart TD
  main["altsnap.c"] --> hooks["hooks.c"]
  hooks --> snap["snap.c"]
  snap --> zones["zones.c"]
  main --> tray["tray.c"]
  tray --> cfg["config.c"]
```

## Essayer
```bash
make
make -fMakefileX64
```

## Coût et pièges
Gratuit. Des antivirus peuvent signaler les binaires ; l'auteur parle de faux positifs.

## Ce que ce n'est pas
Ce n'est pas un gestionnaire de fenêtres en mosaïque.
La documentation d'origine d'AltDrag n'est pas exacte pour ce fork.

## Alternatives
stefansundin/altdrag : projet d'origine, cité par sa documentation.

## Pour toi
À ignorer pour la veille métier : confort de bureau utile sous Windows, sans lien avec la data.

