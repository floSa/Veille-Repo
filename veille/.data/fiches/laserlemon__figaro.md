---
schema: 1
depot: laserlemon/figaro
source_readme_sha: 8f62fdaa25d36b29
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: une personne
alertes: [mainteneur unique, dernier commit ancien]
verdict: ignorer
---

# laserlemon/figaro

> **Configuration d'applications Rails** par variables d'environnement, depuis un fichier YAML non versionné.

## Le problème
Des secrets écrits dans le code ou versionnés fuient, et le développement local mélange les réglages.

## Ce que ça fait vraiment
Charge `config/application.yml`, ignoré par Git, dans `ENV`, avec des valeurs par environnement.
Peut exiger des clés au démarrage.
La commande `figaro` pousse ces valeurs vers Heroku.

## Comment c'est branché
```mermaid
flowchart TD
  RT["railtie.rb"] --> APP["rails/application.rb"]
  APP --> YML["config/application.yml"]
  APP --> ENV["env.rb"]
  BIN["bin/figaro"] --> CLI["cli.rb"]
  CLI --> INS["install.rb"]
  CLI --> HK["heroku_set.rb"]
```

## Essayer
```bash
bundle exec figaro install
figaro heroku:set -e production
```

## Coût et pièges
Ruby et Rails requis. La version 2 est annoncée à l'arrêt par l'auteur ; les valeurs sont converties en chaînes, sans structure imbriquée.

## Ce que ce n'est pas
Pas un coffre à secrets : le YAML reste en clair sur le disque.

## Alternatives
- dotenv : fichiers par environnement et usage hors Rails.

## Pour toi
À ignorer : outil Ruby, et en Python les variables d'environnement avec un fichier non versionné font déjà ce travail.

