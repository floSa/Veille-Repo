---
schema: 1
depot: lscambo13/ElegantFin
source_readme_sha: 1b09a228313490b8
ecrite_le: 2026-12-22
nature: extension
deploiement: rien à installer
prerequis: [service tiers]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [licence copyleft, mainteneur unique]
verdict: ignorer
---

# lscambo13/ElegantFin

> **Thème CSS pour Jellyfin**, pour qui veut moderniser son serveur multimédia sans code.

## Le problème
L'interface par défaut de Jellyfin paraît datée et encombrée sur certains écrans.

## Ce que ça fait vraiment
Restyle les écrans bureau, mobile et TV par une seule ligne d'import CSS.
Des variables permettent d'ajuster arrondis, barres, boutons et étiquettes.
Des modules optionnels couvrent un plugin Media Bar et des couvertures personnalisées.

## Comment c'est branché
```mermaid
flowchart TD
  NI["ElegantFin-theme-nightly.css"] --> VR["ElegantFin-theme-v26.09.05.css"]
  PJ["package.json"] --> PC["postcss.config.js"]
  PC --> MN["build-latest-minified.css"]
  VR --> MN
  MN --> JF["Serveur Jellyfin"]
```

## Essayer
Aucune commande : coller cette ligne dans le champ CSS personnalisé de Jellyfin.
```css
@import url("https://cdn.jsdelivr.net/gh/lscambo13/ElegantFin@main/Theme/ElegantFin-jellyfin-theme-build-latest-minified.css");
```

## Coût et pièges
Le CSS vient d'un CDN tiers et suit la branche main. Sur Jellyfin v12, seul le mode d'affichage legacy est pleinement pris en charge.

## Ce que ce n'est pas
Pas un plugin ni un serveur : uniquement du style.
Le thème du tableau de bord d'administration n'est pas pris en charge.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À ignorer : habillage d'un serveur multimédia personnel, sans lien avec la data ou l'IA.

