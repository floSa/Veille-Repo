---
schema: 1
depot: mulaRahul/keyviz
source_readme_sha: a28e9279bdba5448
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

# mulaRahul/keyviz

> **Affiche à l'écran** les touches et clics, pour tutoriels, démonstrations et présentations.

## Le problème
Pendant une démonstration, le public ne voit pas les raccourcis utilisés.
Les annoncer à voix haute casse le rythme.

## Ce que ça fait vraiment
Capte touches et actions de souris en temps réel et les superpose à l'écran.
Style, filtres, historique, position et animations sont réglables.
Un backend Rust (Tauri) envoie les événements à une interface React.

## Comment c'est branché
```mermaid
flowchart TD
  CR["crates : capture"] --> LIB["src-tauri/src/lib.rs"]
  LIB --> ST["stores : key_event.ts"]
  ST --> PG["pages : visualization.tsx"]
  PG --> KO["key-overlay.tsx"]
  PG --> MI["mouse-indicator.tsx"]
  SET["settings.tsx"] --> ST
```

## Essayer
```bash
git clone https://github.com/mulaRahul/keyviz.git
cd keyviz
npm install
npx tauri build
```

## Coût et pièges
Sur macOS, permissions Surveillance des entrées et Accessibilité obligatoires.
Sous Linux : X11 seulement, à compiler soi-même avec Node et Tauri.

## Ce que ce n'est pas
Pas un enregistreur d'écran. Wayland n'est pas mentionné.

## Alternatives
Aucune nommée dans le README.

## Pour toi
Ignorer pour le travail data ; à garder en tête seulement si tu enregistres des tutoriels.

