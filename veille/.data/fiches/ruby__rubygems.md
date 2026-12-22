---
schema: 1
depot: ruby/rubygems
source_readme_sha: 956cd48ceadf3fc2
ecrite_le: 2026-12-22
nature: outil
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: [licence à vérifier]
verdict: ignorer
---

# ruby/rubygems

> Gestionnaire de paquets de Ruby, avec Bundler, pour les développeurs qui écrivent en Ruby.

## Le problème
Sans gestion des dépendances, chaque machine installe des versions différentes. Une application Ruby cesse alors de se comporter de la même façon partout.

## Ce que ça fait vraiment
La commande `gem` construit, publie, installe et charge des paquets depuis RubyGems.org. Bundler, développé dans le même dépôt, résout les versions d'un projet, les installe et les fige. Les deux partagent leur numéro de version et sortent ensemble. RubyGems est déjà présent avec Ruby.

## Comment c'est branché
```mermaid
flowchart TD
  CLI["gem_runner.rb"] --> CM["command_manager.rb"]
  CM --> IC["install_command.rb"]
  IC --> RES["resolver.rb"]
  IC --> INS["installer.rb"]
  IC --> RF["remote_fetcher.rb"]
  BC["bundler/cli.rb"] --> DEF["definition.rb"]
  DEF --> RF2["bundler/fetcher.rb"]
```

## Essayer
```bash
gem install faraday
bundle init
bundle add rspec
bundle install
bundle exec rspec
```

## Coût et pièges
Gratuit, Ruby 3.0 ou plus récent. La version fournie par le système d'exploitation est déconseillée et se met à jour par son propre gestionnaire.

## Ce que ce n'est pas
Ce n'est pas le registre RubyGems.org, dont c'est le client. Ce n'est pas non plus un gestionnaire de versions de Ruby.

## Alternatives
Aucune nommée dans le README pour la gestion de paquets.

## Pour toi
À ignorer sauf si une de vos briques est en Ruby : un profil data et MLOps vit surtout dans d'autres écosystèmes.

