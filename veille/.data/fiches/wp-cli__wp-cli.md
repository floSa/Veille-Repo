---
schema: 1
depot: wp-cli/wp-cli
source_readme_sha: 40bd57df6bf465e3
ecrite_le: 2026-12-22
nature: outil
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: [mainteneur unique]
verdict: ignorer
---

# wp-cli/wp-cli

> **Ligne de commande** pour administrer WordPress sans navigateur, à destination des développeurs et hébergeurs.

## Le problème
Mettre à jour des extensions ou déplacer une base par l'interface web ne s'automatise pas. Sur plusieurs sites, c'est répétitif.

## Ce que ça fait vraiment
Installe, active et met à jour extensions et thèmes, configure le multisite, importe et exporte des données.
Fait des recherches-remplacements dans la base et vide les transients.
Permet d'enregistrer des commandes personnalisées avec `WP_CLI::add_command()`.
Fournit la complétion pour Bash et ZSH.

## Comment c'est branché
Schéma simplifié d'après la fiche, le diagramme fourni étant générique.
```mermaid
flowchart TD
  CLI["Commande wp"] --> BOOT["WP_CLI/Bootstrap"]
  BOOT --> DISP["WP_CLI/Dispatcher"]
  CFG["Configurator.php"] --> DISP
  DISP --> CACHE["FileCache.php"]
  DISP --> HTTP["RequestsLibrary.php"]
  DISP --> WP["WordPress"]
```

## Essayer
```bash
curl -O https://raw.githubusercontent.com/wp-cli/builds/gh-pages/phar/wp-cli.phar
php wp-cli.phar --info
chmod +x wp-cli.phar
sudo mv wp-cli.phar /usr/local/bin/wp
```

## Coût et pièges
Demande PHP 7.2.24 ou plus, WordPress 4.9 ou plus et un environnement de type Unix, le support Windows étant limité. Un seul mainteneur est désigné.

## Ce que ce n'est pas
Ce n'est pas un outil d'hébergement ni une interface graphique. Sans installation WordPress, la plupart des commandes n'ont pas d'objet.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À ignorer sauf si tu dois scripter un site WordPress, par exemple pour publier des contenus générés, car rien ici ne touche à la data ou à l'IA.

