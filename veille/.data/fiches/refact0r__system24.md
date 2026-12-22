---
schema: 1
depot: refact0r/system24
source_readme_sha: d740b4e09eab939e
ecrite_le: 2026-12-22
nature: extension
deploiement: rien à installer
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [matière insuffisante, mainteneur unique]
verdict: ignorer
---

# refact0r/system24

> **Thème Discord** d'allure terminal, personnalisable, pour ceux qui utilisent des thèmes CSS.

## Le problème
L'apparence standard de Discord ne convient pas à qui préfère un style texte.

## Ce que ça fait vraiment
Fournit une feuille CSS importable par lien, avec des variantes prédéfinies (flavors).
La personnalisation passe par des variables à copier dans le QuickCSS.

## Comment c'est branché
```mermaid
flowchart TD
  MAIN["src/main.css"] --> BLD["scripts/build.js"]
  COL["src/colors.css"] --> BLD
  ASC["src/ascii.css"] --> BLD
  CHK["check-classes.js"] --> MAIN
  BLD --> TH["system24.theme.css"]
  TH --> FL["theme/flavors"]
```

## Essayer
Aucune commande documentée : ajouter `https://refact0r.github.io/system24/build/system24.css` aux liens de thèmes.

## Coût et pièges
Gratuit, MIT. Suppose un client Discord capable de charger des thèmes personnalisés, ce que le README ne détaille pas.

## Ce que ce n'est pas
Pas une application ni un plugin fonctionnel : seulement de l'habillage.
Une mise à jour de Discord peut casser des sélecteurs CSS.

## Alternatives
Aucune alternative nommée ; le thème s'inspire du thème texte de spicetify.

## Pour toi
À ignorer : purement esthétique, sans rapport avec la data ou le MLOps.

