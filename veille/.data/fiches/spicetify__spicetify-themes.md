---
schema: 1
depot: spicetify/spicetify-themes
source_readme_sha: 312dcf42df7e4332
ecrite_le: 2026-12-22
nature: extension
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: []
verdict: ignorer
---

# spicetify/spicetify-themes

> **Collection de thèmes** pour personnaliser l'interface de Spotify via l'outil Spicetify.

## Le problème
Le client Spotify n'offre pas de personnalisation visuelle poussée.
Écrire un thème de zéro suppose de connaître sa structure CSS.

## Ce que ça fait vraiment
Fournit un dossier par thème, avec color.ini et user.css, parfois un theme.js et des scripts d'installation.
On copie les dossiers dans la configuration de Spicetify puis on choisit thème et schéma de couleurs.
Le dossier _Extra ajoute d'autres retouches.

## Comment c'est branché
```mermaid
flowchart TD
  R["spicetify-themes"] -->|git clone| L["Clone local"]
  L -->|cp| T["Dossier Themes de Spicetify"]
  U["Utilisateur"] -->|spicetify config| C["spicetify-cli"]
  T --> C
  C -->|injection CSS/JS| S["Spotify Desktop"]
```

## Essayer
```bash
git clone --depth=1 https://github.com/spicetify/spicetify-themes.git
cd spicetify-themes
cp -r * ~/.config/spicetify/Themes
spicetify config current_theme THEME_NAME
```

## Coût et pièges
Gratuit, mais exige Spicetify et la dernière version de Spotify.
Les versions de Spotify avec blocage de publicités ne sont pas prises en charge ; Dribbblish et Turntable ont leur propre procédure.

## Ce que ce n'est pas
Ce n'est pas l'outil Spicetify lui-même, seulement des ressources graphiques.
Une mise à jour de Spotify peut casser un thème.

## Alternatives
non documenté dans le README.

## Pour toi
À ignorer : pure personnalisation esthétique, sans valeur pour un travail data ou IA.

