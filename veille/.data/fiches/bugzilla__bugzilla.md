---
schema: 1
depot: bugzilla/bugzilla
source_readme_sha: d4c78c4bd7761d6c
ecrite_le: 2026-12-22
nature: service
deploiement: docker
prerequis: [Docker]
cout: gratuit
maturite: éprouvé
gouvernance: fondation
alertes: [licence copyleft]
verdict: ignorer
---

# bugzilla/bugzilla

> **Suivi de bogues web** auto-hébergé, maintenu par des bénévoles de la communauté Mozilla.

## Le problème
Sans outil de suivi, les bogues se perdent entre courriels et discussions.

## Ce que ça fait vraiment
Chaque fonction est un script CGI en Perl à la racine : recherche, pièces jointes, administration.
Le noyau `Bugzilla.pm` gère les bogues, l'authentification et l'accès à la base.
Des gabarits produisent les pages ; une API et des extensions complètent.

## Comment c'est branché
```mermaid
flowchart TD
  BL["buglist.cgi"] --> CORE["Bugzilla.pm"]
  ATT["attachment.cgi"] --> CORE
  CORE --> BUG["Bugzilla/Bug.pm"]
  CORE --> DB["Bugzilla/DB"]
  SETUP["checksetup.pl"] --> DB
  WS["Bugzilla/WebService"] --> BUG
  BL --> TPL["template/en"]
```

## Essayer
```bash
docker compose up
BZ_ALLOW_UNSAFE_UTF8_CONVERSION=1 docker compose up
```

## Coût et pièges
Gratuit, MPL-2.0. La seconde commande force une conversion UTF-8 : sauvegarder avant.
L'adresse et le mot de passe administrateur s'affichent dans la console.

## Ce que ce n'est pas
Ce n'est pas un outil de gestion de projet complet.
Le démarrage Docker sert à découvrir, pas à exploiter en production.

## Alternatives
Aucune nommée dans le README.

## Pour toi
À ignorer, car une équipe data dispose en général d'un suivi intégré à sa forge.

