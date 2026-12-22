---
schema: 1
depot: rafaelmardojai/firefox-gnome-theme
source_readme_sha: ac78b775c524bd3c
ecrite_le: 2026-12-22
nature: extension
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: []
verdict: ignorer
---

# rafaelmardojai/firefox-gnome-theme

> Thème CSS qui donne à Firefox l'apparence des applications GNOME Adwaita.

## Le problème
Firefox détonne visuellement sur un bureau GNOME. L'adapter à la main dans `userChrome.css` est fastidieux.

## Ce que ça fait vraiment
Des scripts copient les fichiers CSS et les préférences dans les profils Firefox, Flatpak et Snap compris. `userChrome.css` importe le thème, découpé en variables, couleurs et zones d'interface. Des options s'activent par préférences booléennes dans `about:config`.

## Comment c'est branché
```mermaid
flowchart TD
  I2["auto-install.sh"] --> I1["install.sh"]
  I1 --> UC["userChrome.css"]
  I1 --> UJ["configuration/user.js"]
  UC --> T["theme/gnome-theme.css"]
  T --> V["theme/variables.css"]
  T --> P["theme/parts"]
```

## Essayer
```bash
git clone https://github.com/rafaelmardojai/firefox-gnome-theme.git
cd firefox-gnome-theme
./scripts/auto-install.sh
```

## Coût et pièges
Gratuit. Le thème modifie l'interface par des moyens non pris en charge par Firefox ; une mise à jour peut le casser.

## Ce que ce n'est pas
Ce n'est pas un thème du magasin d'extensions. Des défauts connus touchent les coins de fenêtre et la couleur des icônes.

## Alternatives
Aucune nommée dans le README.

## Pour toi
À ignorer : pur habillage de bureau Linux, sans aucun apport pour la donnée ou les modèles.

